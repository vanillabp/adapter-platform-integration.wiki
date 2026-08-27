# Message correlation

BPMN message events connect a workflow to the outside world. VanillaBP's API for this is small on purpose: the message's content never travels to the BPMS, because the workflow aggregate is the single source of truth. Incorporate the data of an incoming message into the aggregate first, then correlate. BPMN expressions read the aggregate, not message payloads.

## Correlating with a running workflow

```java
@Transactional
public void paymentReceived(final String rideId, final PaymentDetails payment) {
    final var ride = rides.findById(rideId).orElseThrow();
    ride.setPayment(payment.amount());               // aggregate = source of truth
    processService.correlateMessage(ride, "PaymentReceived");
}
```

- **Call within a transaction:** the correlation runs AFTER your commit on every BPMS (transaction-outbox pattern), so a rollback takes it with it. An embedded engine could join your transaction and deliberately does not: a command which loses a concurrency conflict leaves that transaction rollback-only, so it cannot be repeated inside it, while the outbox repeats it until it succeeds. What such an engine still answers while your transaction is open is on the [Camunda 7 adapter's](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Transactional-behavior) wiki. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#2-a-workflow-is-progressed-after-the-callers-transaction-committed)
- **The BPMS running the workflow is located automatically** by probing the prioritized adapters (cached after the first successful lookup), so the [migration feature](BPMS-migration) applies to correlation, too.
- **Unknown workflow:** a guiding `WorkflowNotFoundException` explains the causes (never started, started elsewhere, already ended) and points to `startWorkflowByMessage` if starting was intended. A workflow reported as completed makes correlating a warned no-op.
- **Correlating right after the start is fine**, also on a BPMS which needs a moment before it can find a workflow it just created: VanillaBP knows where it started that workflow and keeps asking there, see [the election cache](BPMS-migration#the-election-cache).
- The technical correlation key is the workflow aggregate's ID, so nothing has to be modelled for it (see the BPMS specifics below).

## Correlation ids: several occurrences of the same message

`correlateMessage(aggregate, messageName, correlationId)` disambiguates BETWEEN waiting occurrences of the same message within one workflow (e.g. one catch event per ordered item). Whether the BPMN model has to be prepared for it, and how the id is matched against the waiting occurrence, is BPMS-specific (see below).

## Idempotency

- **With a correlation id** the operation deduplicates the correlations which are still waiting to reach the BPMS. Scheduling the same correlation twice inside one transaction, or again before the first one was dispatched, is a no-op; correlating the same message name and correlation id again after the first one reached the BPMS is a NEW operation and is carried out. That is what makes a second round of a loop work: an offer round which asks partner 42 again sends the same message name with the same correlation id, and VanillaBP no longer swallows it. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#22-an-idempotency-key-says-an-operation-is-planned-once-not-that-it-ever-happened)
- **Without one there is NO deduplication**, on purpose: the same message may legitimately arrive several times over a workflow's lifetime. As a consequence, a crash between dispatch and acknowledgement may correlate twice (at-least-once). Model catch events idempotently or use correlation ids where this matters.

### Correlating from inside a task handler

A correlation planned while a `@WorkflowTask` method runs carries the element instance the BPMS is running, invisibly and without you passing anything. That is what tells the elements of a multi-instance activity apart: a **multi-instance call activity** starts a called process which is a secondary workflow of the SAME aggregate, so three elements share workflow module, BPMN process and aggregate ID down to the character. Where their correlation id comes from business data and is the same for all three, only the activation differs, and it is enough. The same holds for a workflow the BPMS started itself. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#23-a-key-names-the-activation-which-planned-it)

Two correlations planned by ONE activation still collide, because both are waiting when the second one is scheduled. A loop which correlates twice in one pass of one handler needs a correlation id per round.

An adapter which cannot name its activations reports none, and then everything below applies unchanged.

### Correlating from outside a task handler

A REST endpoint, a scheduler or a thread your handler started itself has no activation to name, so two correlations of the same message name and correlation id for one aggregate are indistinguishable from a repeat of one another. There the correlation id is the only thing which can differ, so take it from whatever the business data offers: the item, the partner, the round number. One id for the whole loop is what breaks.

Nothing is dropped silently. VanillaBP logs a warning naming what was not planned, and it names both causes, because it cannot tell them apart: a repeated dispatch of a correlation which happened already loses nothing, a second legitimate correlation loses the message. The warning also says whether it saw an activation, because the remedy differs. If you find it in a log, the workflow it names may be waiting for a message which will never arrive.

### What a repetition costs on Camunda 8

The cluster deduplicates as well, and its window is a different length. Camunda 8 rejects a second publication of the same message id for as long as the message time-to-live lasts, which is one hour unless the application sets `message-time-to-live` itself. So on Camunda 8 a repetition of the same message name and correlation id for one aggregate is swallowed by the ENGINE within that hour. No VanillaBP setting shortens it, so varying the correlation id is the only way around it. The adapter logs the refusal, naming both possible causes for the same reason as above.

**Multi-instance siblings depend on the adapter's message id.** VanillaBP hands the activation to the adapter when the entry is dispatched, and an adapter which derives a message id of its own puts it in there. Where it does not, the three elements of a multi-instance call activity are three operations for VanillaBP and one message for the cluster, and they need a correlation id of their own.

## Starting a workflow by message

`startWorkflowByMessage(aggregate, messageName)` starts a workflow through its BPMN **message start event**. Start semantics apply: the highest-priority adapter starts, and at most one workflow is started per aggregate (idempotent like `startWorkflow`).

## BPMS specifics

### What a model has to carry so it correlates

The same model correlating on every BPMS is the point of the migration feature, and correlation is the one place
where that costs a modelling step. Without a correlation id nothing has to be modelled anywhere. With one, Camunda 7
and Camunda 8 each want something, and they want different things:

| BPMS | With a correlation id, the model has to | Without one | What the adapter does for you |
|---|---|---|---|
| Camunda 7 | carry a LOCAL variable named `<primary bpmnProcessId>-<messageName>` at the scope waiting for the message, holding the expected id. The multi-instance body creating one catch event per element is where it is usually set | nothing | correlate by the business key, which is the aggregate's ID, within the module's tenant |
| Camunda 8 | model the `zeebe:subscription` correlation key expression explicitly. Your id becomes the message's correlation key | nothing | inject `=<aggregate-ID variable>` as the correlation key of every message subscription which has none, at deployment. A model written for version 1 therefore deploys unchanged [(why)](https://github.com/vanillabp/camunda8-adapter/blob/main/DECISIONS.md#5-the-deployed-model-is-rewritten-so-the-cluster-can-do-what-an-embedded-engine-does-for-free) |
| Process-Engine-API | nothing | nothing | send `correlationKey = correlationId`, and the aggregate's ID where you passed none |

So a model which correlates by aggregate ID moves between the three without a change, and a model using correlation
ids needs the local variable on Camunda 7 and the subscription expression on Camunda 8. The details, including what
the adapter writes into the deployed model, are on each [adapter's](BPMS-adapters) *Configuration* page:

1. *Camunda 7* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration#the-bpmn-model-for-camunda-7)
1. *Camunda 8* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#the-bpmn-model-for-camunda-8)
1. *bpm-crafters Process-Engine-API* — [Learn more...](https://github.com/vanillabp/process-engine-api-adapter/wiki/Configuration#the-bpmn-model-for-this-adapter)

### What the call checks before your transaction commits

Correlating happens after your commit, so what fails at your call site is whatever the BPMS can be asked while the
transaction is still open. That is not the same everywhere, and the reason is worth more than the rule [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#3-phase-one-asks-phase-two-acts):

- **Camunda 7** fails your transaction when no execution of that workflow waits for the message, and with a
  correlation id, when none expects that id. The engine is in your JVM and answers from your own transaction, so
  the check costs nothing.
- **Camunda 8** checks the MODEL and not the cluster: the message name has to be declared by a BPMN model of the
  workflow module this application version deployed. A missing SUBSCRIPTION is not an error there, because the
  cluster buffers a published message for its time-to-live and a workflow arriving at its catch event later still
  gets it. Asking the cluster would also mean reading its eventually consistent storage while your transaction
  waits. What the model check does catch is the mistake a search would have caught anyway, a typo or a message
  renamed in the model.
- **The Process-Engine-API** checks nothing: its correlation command cannot carry the preflight mode
  ([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 11), so a
  correlation nothing waits for is discovered when the entry is dispatched.

An application which learned on Camunda 7 that correlating without a waiting subscription fails immediately
therefore has to unlearn it before moving to Camunda 8, where the message waits an hour instead.


## Neither is a changed aggregate

Correlating a message advances a workflow waiting for it. If all you want is that the BPMS SEES the current state of your aggregate - because a conditional event waits for it, or a gateway is evaluated before your next task runs - push the aggregate instead of inventing a message for it: [Telling the BPMS that the aggregate changed](Workflow-aggregates#telling-the-bpms-that-the-aggregate-changed).

## Signals are not messages

A message is addressed to ONE workflow: VanillaBP locates the BPMS holding it and correlates there. A signal is a broadcast - every subscription in the workflow module's scope reacts, and processes with a signal start event are started by it. Consequently `sendSignal` takes no workflow aggregate [(why)](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md#6-a-signal-is-a-broadcast-within-one-workflow-module):

```java
processService.sendSignal("DriversStrikeStarted");
```

- **Its scope is the workflow module of the `ProcessService` you called.** A signal is a broadcast across PROCESSES, not across modules: a workflow module is a scope of its own, isolated by a tenant or by prefixed identifiers, and VanillaBP addresses exactly that scope - with the client and the tenant configured for the adapter, and with the module's prefix applied to the signal name where the module prefixes its identifiers. If you want a signal in several modules, send it through the `ProcessService` of each of them: which modules are meant is a business question, not one VanillaBP can answer for you.
- **It reaches every BPMS the workflow module is deployed to**, not only the one a particular workflow runs in. While a migration is under way, the workflows waiting for the signal are spread across the BPMS, and a broadcast reaching half of them would be worse than none.
- **It needs a transaction**, like every operation which reaches a BPMS: the broadcast is planned in your transaction as an outbox entry and happens once that transaction committed, on an embedded BPMS as well as on a remote one. A rolled-back transaction broadcasts nothing.
- **It is not buffered.** A signal reaches whoever waits for it at that very moment; a workflow arriving at its catch event a second later gets nothing. That is BPMN's definition of a broadcast, not a VanillaBP limitation - where you need a delivery that waits for its recipient, correlate a message to that workflow instead.
- **It cannot be deduplicated.** A signal carries no key a BPMS could recognize a repetition by, so the at-least-once dispatch of the outbox may broadcast a second time after a crash. Model your processes to tolerate that, or use a message where you need one delivery to one workflow.
- **The name you pass is the name you modelled.** Where the workflow module prefixes its identifiers, VanillaBP scopes the signal name on the way out - your code never sees a prefix.

There is deliberately no way to send a signal to a single workflow. Camunda 7 could do it, Camunda 8 cannot, and an API which works on one BPMS and silently does something else on another is worse than none. Use a message for that case - that is what messages are for.

| BPMS | How it broadcasts |
|------|-------------------|
| Camunda 7 | `RuntimeService.createSignalEvent` after the caller's transaction committed (through the outbox, like every operation progressing a workflow), on the engine of that adapter id, for the module's tenant (or tenant-free with the prefixed signal name where identifiers are prefixed). |
| Camunda 8 | `BroadcastSignal` after the commit, through the outbox, with the client and tenant of that adapter id (or the prefixed signal name where identifiers are prefixed). |
| Process-Engine-API | `SignalApi.sendSignal` after the commit. An engine implementation without that API says so instead of dropping the signal. |

One consequence of the mode `none`: it scopes nothing, so neither a tenant nor a prefix separates the workflow modules in the BPMS - a signal then reaches every subscription of that BPMS which uses the same name, whatever module it belongs to. That is the price of the mode, and the reason the default is not `none`.
