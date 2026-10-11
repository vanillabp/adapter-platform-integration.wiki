A method annotated with `@WorkflowTask` processes a BPMN task (service task, send task, ...). VanillaBP wires it to the task by convention (the method's name matches the BPMN task definition) or explicitly (`@WorkflowTask(taskDefinition = "...")` or `@WorkflowTask(id = "...")` for wiring by BPMN activity ID).

```java
@WorkflowTask
public void processPayment(final Ride ride) {
    // load nothing, save nothing: the aggregate is loaded before and saved after
    ride.setPaymentProcessed(true);
}
```

1. [The execution contract](#the-execution-contract)<br>
   What VanillaBP does around your method, on every BPMS and every platform.
1. [What happens when my handler throws?](#what-happens-when-my-handler-throws)<br>
   The three outcomes, the one annotation of yours which breaks them, and where an error goes which the
   called process does not catch.
1. [A repeated delivery does not run your handler again](#a-repeated-delivery-does-not-run-your-handler-again)<br>
   The delivery record, what it remembers, and how long it is kept.
1. [Parameters](#parameters)<br>
   What a handler may take, and what a `@TaskParam` is for.
1. [Completing and canceling asynchronous tasks](#completing-and-canceling-asynchronous-tasks)<br>
   A task which returns before the work is done, and how it is finished later.
1. [Two task events, and the life cycle BPMN describes](#two-task-events-and-the-life-cycle-bpmn-describes)<br>
   Why `TaskEvent.Event` has two values although the specification describes eleven states.
1. [An open task and how old it is](#an-open-task-and-how-old-it-is)<br>
   What VanillaBP measures about a task nobody completes, and what it can do about it.
1. [User tasks](#user-tasks)<br>
   What is different about a task a person completes.
1. [Wiring validation at startup](#wiring-validation-at-startup)<br>
   What the boot checks between your BPMN and your methods, why a process belongs to one workflow aggregate,
   and what the boot says when something does not match.
1. [A handler method VanillaBP does not see](#a-handler-method-vanillabp-does-not-see)<br>
   Two ways of writing one which is right there in your source and never runs.
1. [BPMS specifics](#bpms-specifics)<br>
   Where the adapters' own pages carry the rest.
1. [Versions of a process](#versions-of-a-process)<br>
   Serving several generations of a model from one code base, what that costs, and how a renamed process
   keeps being served.
1. [Task-scoped adapter configuration](#task-scoped-adapter-configuration)<br>
   Adapter properties which can be set for a single task.

## The execution contract

Whenever the BPMS delivers a task, VanillaBP runs the handler within one transaction: the workflow aggregate is loaded by its ID, the method is invoked with bound parameters and the aggregate is saved. You never manage the transaction or persistence yourself, and the same contract applies on every BPMS adapter and platform. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#11-when-vanillabp-calls-the-application-a-transaction-for-that-aggregate-is-open)

## What happens when my handler throws?

There are exactly three outcomes:

| Handler behavior | Task | Aggregate changes | Use it for |
|---|---|---|---|
| returns normally | completed | committed | the regular case |
| throws `TaskException` | completed with a **BPMN error** (the exception's error code) | **committed** | expected business errors modeled as error boundary events in the BPMN |
| throws anything else | **not** completed | **rolled back** | unexpected technical failures, where the BPMS' retry semantics apply |

Notes:

- `TaskException` is *not* a failure [(why)](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md#4-a-taskexception-is-a-business-outcome-not-a-failure): the error code routes the workflow through an error boundary event, and everything the handler changed on the aggregate **is persisted**. (In VanillaBP 1 this required `@Transactional(noRollbackFor = TaskException.class)` on the service. In version 2 the transaction is managed by VanillaBP and this behavior is built in, so do not add your own `@Transactional` to `@WorkflowTask` methods.)
- Any other exception rolls the transaction back: the aggregate stays untouched and the task remains open. What happens next is defined by the BPMS (typically a retry with the same task), see the adapter's documentation for its retry configuration. The contract "exception = retry, no partial state" is identical across all adapters.
- The commit itself can fail too: as soon as a process holds more than one token, a second branch writes the same workflow aggregate, and with a version attribute on the aggregate that collision surfaces in the commit VanillaBP performs. What happens then, and how to avoid the collision in the first place, is described by [Two writers on one aggregate](Workflow-aggregates#two-writers-on-one-aggregate).
- Handlers on remote BPMS may be invoked *at least once*. VanillaBP remembers what it processed and answers a repeated delivery from that record, see [A repeated delivery does not run your handler again](#a-repeated-delivery-does-not-run-your-handler-again) - the rule to key business decisions on aggregate state still holds for everything a record cannot cover. Whether the case applies at all is a property of the BPMS, see [your adapter's wiki](BPMS-adapters).

### Where that error goes

The error code is not a message to your application. It is a trigger in the model, and the model decides what it
reaches. BPMN settles that: the error is caught by the error boundary event of the nearest enclosing activity
whose error code matches, or which names no code at all and therefore catches any. A boundary event further out
only sees the error where nothing closer to the throw caught it, and nothing in between runs. An error boundary
event always interrupts, because the activity it sits on could not be completed. An error end event inside a
subprocess ends everything still running in that subprocess, not only the branch which reached it.

VanillaBP changes none of that and adds nothing to it. It provides the way in from your code and nothing else:
no code of VanillaBP reads the error boundary events of your model, none of them checks that the code you throw
can be caught somewhere, and there is no API to catch or re-route an error from the application side. The code
travels to the engine as you wrote it, translated only the way every other identifier is: under `use-prefix` an
error code carries the workflow module id, both where the model declares it and where your handler throws it,
see [what prefixing does](Workflow-modules#what-prefixing-does-and-what-it-does-not).

A `TaskException` can carry an error name next to the code, `new TaskException("Documents missing",
"documents-missing")`. The code is what the model catches by; the name travels to the engine as the message of
the error, so the name is what an operator reads. The single-argument constructor uses the code for both.

The blueprint [`bpmn-error-escalation`](https://github.com/vanillabp-blueprints/bpmn-error-escalation-springboot)
has the whole path in one model, and it runs unchanged on both Camunda engines.

And when nothing catches it? That is the one thing BPMN leaves open, and the engines use the freedom
differently: one ends the workflow quietly, another holds it at an incident. Your application is not told
either way, because VanillaBP never learns it. What your BPMS does is on its adapter's *Deviations* page, and
it is worth reading before a model relies on a code being caught somewhere.

### An escalation your code cannot raise

BPMN has a second way of saying that something went differently than planned. An error says the activity cannot
be completed, an escalation says somebody should know while work carries on. VanillaBP offers no way into the
second one. A `TaskException` carries an error code and nothing else, and no method of `ProcessService` raises
an escalation.

A model can still escalate, because an escalation is thrown by an event rather than by a program. The blueprint
above has one: inside a subprocess an escalation throw event reports the large amount, a non-interrupting
boundary event catches it, and a branch of its own informs the supervisor while the subprocess carries on. No
line of Java knows that this happens. Where the decision to escalate depends on data, write that data onto the
workflow aggregate and let a gateway in front of the throw event read it.

What VanillaBP does with escalations is what it does with message and signal names: under `use-prefix` an
escalation code is deployed with the workflow module id in front of it, so two modules do not take each other's
escalations, see [what prefixing does](Workflow-modules#what-prefixing-does-and-what-it-does-not). Nothing else
of VanillaBP looks at an escalation.

### Your own transaction annotation breaks this contract

The three outcomes above hold as long as VanillaBP owns the transaction of the handler. A transaction annotation of your application joins that transaction, and its interceptor marks the transaction rollback-only the moment an exception passes it. A `TaskException` is an ordinary `RuntimeException` for the interceptor, so the aggregate changes VanillaBP promises to commit are gone. The mark cannot be cleared afterwards, neither in Spring nor in JTA, so VanillaBP cannot repair the situation. It makes it visible instead:

- **The application does not boot** when a `@WorkflowTask` method is covered by a transaction annotation your platform honors, whether that annotation sits on the method, the class, a superclass, an interface or a custom annotation of yours carrying it. The message names the class, the method and the remedies. Methods calling `ProcessService` still need a transaction of their own, so annotate those instead of the whole class.
- **Which annotations count is the platform's answer, not VanillaBP's.** Spring Boot honors its own `@Transactional`, `jakarta.transaction.Transactional` and `jakarta.ejb.TransactionAttribute`. Quarkus honors `jakarta.transaction.Transactional`, and Spring's `@Transactional` only with the extension `quarkus-spring-tx`, which maps it onto the JTA annotation including the rollback rules; without that extension the annotation is inert on Quarkus, and `@TransactionAttribute` has no meaning there at all. An annotation your platform does not honor never fails the boot, it produces a warning naming the method, because the transaction boundary you declared does not exist anywhere in your application.
- **A rollback rule excluding `TaskException` is accepted** instead of removing the annotation, which is what a VanillaBP 1 application already carries: `@Transactional(noRollbackFor = TaskException.class)` for the Spring annotation, `@Transactional(dontRollbackOn = TaskException.class)` for the `jakarta.transaction` one. A propagation that does not join an existing transaction (`REQUIRES_NEW`, `NEVER`, `NOT_SUPPORTED`) passes as well, because your rollback then stays inside your own transaction.
- **The task fails with a guiding message** when the annotation sits on a bean the handler calls, where no startup check can see it. VanillaBP asks the transaction for its state after the handler ran and turns the silent data loss into an error naming the workflow module, the BPMN process, the task and the handler method. This also covers the case without any `TaskException`: a handler that catches the exception of a nested transactional call and returns normally would otherwise report the task as completed while nothing was persisted.

`javax.transaction.Transactional`, carried over from Spring Boot 2, is the most common case of an annotation nobody honors any more: it fell out with the move to the Jakarta namespace. VanillaBP names the method in a warning, and it is worth checking the rest of your application for the same annotation, where it does nothing just as silently.

### An error which leaves a called process

Where the code of your `TaskException` is caught is the model's business, and the search for a handler
does not stop at the process the task belongs to. A called process which catches the code nowhere hands
the error up to the call activity which started it, and an error boundary event drawn there catches it.
That is what BPMN asks for, and it was measured on a Camunda 8 cluster, with a called process raising
the code and a caller catching it on the boundary.

So the error your handler raises can end a called process and carry the caller on a different path,
while everything the handler wrote on the aggregate is committed. The aggregate is the same one on both
sides of the call as long as the called process works on it, which is the rule the
[wiring validation](#wiring-validation-at-startup) describes.

One construct does not travel that way on Camunda 8. A compensation throw event in the caller does not
reach the compensation handlers of a called process, so undoing across the call boundary is something
the model has to arrange. [Compensation](Compensation) has the rest of it, and the exception itself is
on the [Camunda 8 adapter's](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Deviations)
*Deviations* page.

## A repeated delivery does not run your handler again

A remote BPMS hands a task out again whenever it did not learn the result: your handler committed, the process
crashed before the result reached the BPMS, and the task is still open as far as the BPMS can tell. VanillaBP
therefore writes a record of every processed delivery **in the transaction of the handler**, and answers a
repeated delivery from that record instead of invoking the method a second time. The BPMS gets the recorded
outcome again, which is what it was missing. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#6-a-processed-delivery-is-written-down-and-a-redelivery-is-answered-from-the-record)

```yaml
vanillabp:
  adapters:
    my-bpms:
      deduplicate-deliveries: false        # default: true
```

The switch belongs to an adapter, so it may be set for a workflow module, for a single workflow and for a single
task as well: [the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at). Turn it
off where your handlers are idempotent anyway and you would rather see them run.

The records are stored in the database your workflow aggregates live in, in a table `VANILLABP_TASK_DELIVERY`
respectively a collection `vanillabp-task-deliveries` VanillaBP creates itself. On MongoDB
`vanillabp.outbox.mongo.delivery-collection` gives that collection a name of your own, and on a relational
database `vanillabp.outbox.jdbc.delivery-table` does the same for the table. Whichever name you pick, it has to
differ from the one the outbox and its payloads carry, because those lie in the same database: two stores in one
place would read and delete each other's records, so the startup ends and names both keys. The table is created
unless `vanillabp.outbox.create-schema` says otherwise, and `vanillabp.delivery.retention` decides how long a
record is kept: once that period passed, seven days by default, the record is gone and a delivery repeated later
than that reaches your handler again.

Both prefixes belong here, and the cut between them is the same wherever they turn up. The store is written
under `vanillabp.outbox`: its name, whether VanillaBP creates it and whether the default exists at all, because
VanillaBP builds it the way it builds the store the outbox itself writes to. The period is written under
`vanillabp.delivery`, because it decides whether a late redelivery runs your code again, which is more than the
outbox' own retention decides.

Which tasks such a read names is worth saying out loud, because the answer is not "all of them". The table holds
the work your application was handed, so a task reaches it only where a `@WorkflowTask` method served it. A user task
nobody wrote a method for is delivered and completed like any other, but it leaves no record and no read will name
it. That is a valid way to model: an order like "set the machine to x" can be a real user task which no software can
check and which changes nothing about the aggregate except that somebody did it, and the process and the task list
carry it. If your extension has to name those as well, it has to ask the BPMS, which is the round trip this table
exists to save.

VanillaBP creates the indexes it reads this table by, and one of them is worth knowing about. An extension asking
which tasks of a workflow are still open reads by the workflow aggregate, and the column holding the aggregate id is
1024 characters wide, which is more than MySQL with utf8mb4 and DB2 with 4K pages allow in an index key. So the
shipped index narrows the read to the records which are open rather than to one aggregate. What this costs grows
with the number of tasks your whole application holds open at one time, not with the number of tasks of the workflow
being asked about.

We measured it in September 2026, on PostgreSQL 16.15 and on MongoDB 7.0.40, with the table in memory. Each figure
is the median of a thousand calls, and every call answered three open tasks:

| concurrently open tasks | PostgreSQL | MongoDB |
|------------------------:|-----------:|--------:|
| 500                     | 0.22 ms    | 0.29 ms |
| 5000                    | 0.68 ms    | 0.28 ms |
| 50000                   | 5.73 ms    | 0.27 ms |
| 100000                  | 14.70 ms   | 0.27 ms |
| 500000                  | 34.30 ms   | 0.27 ms |

MongoDB indexes the aggregate id itself, which its engine allows, so its answer is the size of your question rather
than the size of your collection. On PostgreSQL the read follows what your application holds open. Up to ten
thousand open tasks it costs about a millisecond, which disappears next to the round trip to your BPMS, and at fifty
thousand it is still under six milliseconds. Past a hundred thousand PostgreSQL stops using the index and reads the whole table,
and from there the history you have collected counts as well.

Below that point the history barely counts. Five hundred open tasks were answered in 0.2 ms next to two hundred
thousand finished ones and in 3.2 ms next to a million, and a second million changed nothing, so that is a step and
not a slope. The step is two parallel workers PostgreSQL starts because it misjudges how much of the table is open,
not a longer read.

If those sizes are yours, add an index over `AGGREGATE_ID` yourself, spelled the way your database wants it. On
PostgreSQL, where we measured it, `CREATE INDEX VANILLABP_TASK_DELIVERY_AGG ON VANILLABP_TASK_DELIVERY
(AGGREGATE_ID)` brought every size in the table above to 0.14 ms. MySQL needs a prefix length, `AGGREGATE_ID(255)`,
and DB2 with 4K pages needs a table space with larger pages. And please open an issue, so we learn which sizes this
really happens at and whether VanillaBP should ship that index itself.

**This number decides correctness, which is why it has one of its own.** [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#24-what-a-number-decides-is-what-decides-whether-it-gets-a-property-of-its-own) It used to be
`vanillabp.outbox.retention`, and on the outbox side that number decides nothing about correctness any more -
deduplication there ends with the dispatch, and the retention only keeps a dispatched entry readable for whoever
looks at the table during support. An installation which shortened it to keep the outbox table small was shortening
this window with the same hand. Where you do not set `vanillabp.delivery.retention`, it still follows
`vanillabp.outbox.retention`, so nothing changes by upgrading, and VanillaBP says at startup which of the two
applies. Unlike the rest of `vanillabp.delivery.*` this one is read globally and cannot be set per workflow module:
one cleanup per store deletes by age across the whole table.

How long is long enough? Long enough to cover the largest gap between a handler running and the last redelivery of
that work, and the part nobody can compute for you is how long your application is stopped: a stopped application
refreshes nothing, and the first cleanup run after it starts deletes what expired meanwhile. No adapter can bound
that either - what an adapter knows is how often it hands unacknowledged work out again, which is minutes to hours
and says nothing about the horizon. The period counts from the last delivery VanillaBP answered from that record,
so a task your application leaves open keeps its record for as long as the BPMS asks about it.

A record may also outlive its retention, and that is deliberate. The cleanup looks once an hour and deletes only
where a delivery was recorded since its last run, so an application which records nothing is never woken for a
statement which would find nothing. What stays behind is the last batch before it went quiet, until it is used
again or until it restarts. Keeping a record longer is the safe side of this window: a record which is still there
answers a redelivery from the record, and one which is gone runs your method again.

**Replacing the backend of a BPMS needs one step of yours.** A record is remembered under the adapter id together
with the identity the BPMS gave that delivery, so two configured BPMS never answer for each other, however alike
their identities look. What that keying cannot catch is one adapter id whose backend was rebuilt: a restored or
freshly created installation hands its identities out from the beginning again, so a record written before the
rebuild can answer a delivery made after it, and that task is skipped without your handler being called and without
a word in the log. So delete the records of that adapter id when you replace its backend. Where a BPMS can be
rebuilt that way, [its adapter's wiki](BPMS-adapters) names the step and the statement to run (Camunda 8:
[replacing a cluster](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#a-task-nobody-completes)).
Deleting costs nothing but the deduplication window, since a record only ever speaks about work which is committed.

### The record also says which BPMS holds the task

A task whose handler declared `@TaskId` waits for your `completeTask`, and that call has to reach the BPMS holding the
task. Asking every configured BPMS for it is what the [migration feature](BPMS-migration) is built on, and on a remote
BPMS it is a round trip - on Camunda 8 the very command the adapter sends again a moment later to check that the task
is still there.

The record of that task's delivery answers the same question. It names the BPMS which handed the task out, it lives in
the database of your workflow aggregate, and it is read inside the transaction you are in anyway, so every instance of
a [cluster](Running-more-than-one-node) sees it. Once your completion reached the BPMS, VanillaBP notes that in the record too - which is what makes
a second `completeTask` the warned no-op it always was, again without asking anybody.
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#30-a-task-operation-is-routed-by-the-record-the-delivery-of-that-task-wrote)

Nothing changes for you: where there is no record, VanillaBP asks the adapters exactly as before. That is the case with
`deduplicate-deliveries: false`, after the retention deleted the record, for tasks which were already open when you
deployed this version, and on an embedded engine like Camunda 7 - which writes no records at all, because it delivers
inside your transaction and loses nothing by being asked.

A push into the scope of a task is routed the same way. `aggregateChanged(aggregate, taskId)` writes its values into
the workflow rather than into the task, but the task it names is open, and the BPMS holding an open task is the BPMS
holding the workflow around it - so that call is answered from the record too, which on Camunda 8 saves a search
of the cluster. The overload without a task id names nothing to look up and asks the adapters as it
always did, and once the task has been completed the record stops answering for the push: a task which is over says
nothing about a workflow which may well still be running.

Two things the record does not change. The dispatch after your commit elects by asking, so a workflow which moved to
another BPMS in the meantime is still found. And a task which disappeared between the delivery and your call - an
interrupting boundary event fired, the instance was terminated - still fails your call synchronously, because the
adapter checks that before your transaction commits.

How often the record answered is `vanillabp.task.elections.from.record`, see [observability](Observability#the-metrics).

Applications which manage their database schema themselves need the four columns this uses, `TASK_ID`,
`TASK_CLOSED_AT`, `BPMN_ELEMENT_ID` and `WORKFLOW_ID`, plus an index on `TASK_ID` and one on `WORKFLOW_ID`: the
changelog of `io.vanillabp:vanillabp-schema` ships them, and VanillaBP names them at startup where they are missing.
`BPMN_ELEMENT_ID` says which element of the model a record belongs to, which is what lets an extension show a task in
its place in the model. `WORKFLOW_ID` says which workflow of the BPMS it ran in: it lets you follow a task into the
tooling of that engine, and VanillaBP reads the open tasks of one workflow by it whenever a job of that workflow
arrives. That read happens per job rather than per screen, which is why this column carries an index and the
aggregate's id does not.

### The table also says where a workflow runs

A row of this table is a processed delivery, or it is the start of a workflow. The column
`RECORD_KIND` says which of the two, and a start row carries the workflow aggregate and the id that
workflow has in your BPMS. Nothing about a task, so no answer about open work counts it.

What it saves you is a question VanillaBP has to answer for every operation about a workflow:
which of your configured BPMS holds it. Without the row every one of them is asked in turn, and on
a BPMS which answers such a question from a read model its exporter feeds, none of them answers at
all in the first seconds after a start. With the row the answer is a lookup in your own database.

You do not write the row and you do not read it unless you want to. It is written when a workflow
starts, in the transaction which persists the aggregate where your BPMS reports the start itself,
and right after the start reached your BPMS where VanillaBP started it. The one thing worth knowing
about that second case: a workflow of a remote BPMS comes into existence after your transaction
committed, so a report of a changed aggregate in that transaction finds no id yet. There is no
instance to name there either.

Every row also says which version of its process the workflow runs on, in the column
`PROCESS_VERSION`. That is the version as your BPMS counts it: a number on Camunda 7 and Camunda 8,
a version tag where the BPMS has only that. A delivery row and a start row both carry it, wherever
your adapter names it. It stays empty where your BPMS has no versions.

An extension which wants the id asks for it, and it gets the version with it, see
[extensions](Extensions#where-a-workflow-is).

Applications which manage their database schema themselves need the column, `VARCHAR(32)`, filled
with `TASK_DELIVERY` for the rows which are already there and `NOT NULL` from then on. `OUTCOME`
becomes nullable in the same step, because a start reports no outcome. The index over the open rows
is rebuilt with `RECORD_KIND` in front of `OUTCOME`. `PROCESS_VERSION` is a nullable
`VARCHAR(255)` without an index. The changelog of `io.vanillabp:vanillabp-schema` does all of it,
and VanillaBP names what is missing at startup.

### How long a delivery is remembered

Until the workflow ends, or until the retention passed, whichever comes first. The second half is the default and
is all there is unless you switch the first one on:

```yaml
vanillabp:
  delivery:
    release-on-workflow-end: true      # default: false
  workflow-modules:
    loan-approval:
      delivery:
        release-on-workflow-end: false   # this module keeps its records
```

A start row is not in any of this. It is kept for `vanillabp.delivery.workflow-start-retention`,
thirty days by default and counted from the start, and the end of its workflow does not take it.
That is on purpose: changes to a workflow aggregate keep arriving after its workflow ended, from
your own `@WorkflowEnded` method and from whoever maintains the business data of a finished case,
and each of them may want to name the workflow. When the period passes, the id is not known any
more, so such a report finds no id and is dropped without a word. `0` keeps the rows for good.

If a period is the wrong shape for you, say so with the aggregate instead:

```yaml
vanillabp:
  delivery:
    workflow-start-retention: 90d                      # default: 30d
    keep-workflow-start-while-aggregate-exists: true    # default: false
```

Switched on, VanillaBP loads the workflow aggregate by its id before it deletes such a row and
keeps the row while that aggregate is there. It is exact where a period is a guess, and it costs one
read of your database per expired row, which is why you ask for it rather than find it switched on.
A thousand rows are looked at per hour and the rest waits for the next hour. Where your persistence
cannot load an aggregate by its id - a custom `AggregatePersistenceAware` which does not implement
`loadById` - the row is kept rather than deleted on a guess, and VanillaBP says so once.

Nothing of an ended workflow can be redelivered, so its records are deleted right there, in the transaction of the
end notification. The retention period cannot know that: seven days are too long for a busy application and too
short for a task which really is open longer than that. What gets deleted is bounded by workflow module, BPMN
process, workflow aggregate and by the moment the end was reported, so a second workflow on the same aggregate
keeps the records it writes afterwards.

It is off by default because it costs something: VanillaBP asks the BPMS to report the end of a workflow only where
that end is used, so switching this on attaches a listener respectively a worker to every deployed process of the
module. Leaving it off is also the way to keep the records around for support.

The retention stays what cleans up everything the end of a workflow cannot: workflows still running, aggregates
whose workflow never ends, and stores which do not implement the deletion. A store of your own says whether it can
by implementing `TaskDeliveryLog.releaseRecordsOf(...)`; where it does not and you switched the release on, the
startup says so and the retention does the work. The two built-in stores delete by workflow module, BPMN process
and aggregate id, so a large table wants an index over those columns.

Three things this does not cover, and they matter more than the feature itself:

- A handler which threw leaves no record. The transaction rolled back and took the record with it, so the BPMS'
  retry runs the handler once more. That is unchanged behaviour, and the reason a record is never written before
  the work it stands for.
- Two deliveries of the same task running at the SAME time both find no record and both run - the BPMS handed the
  task out again while your handler was still working, and a record can only speak about work which is committed.
  Everything a handler does outside its transaction, a mail for instance, therefore stays your business, and the
  rule to key such decisions on the state of the workflow aggregate is what carries it. You do get told: the
  delivery which finds the record already written logs one WARNING naming the task, the workflow, the adapter and
  the delivery key, and it is counted as `vanillabp.task.redeliveries.concurrent` (see
  [the metrics](Observability#the-metrics)). Nothing is rolled back, since both handlers really ran. Where your
  BPMS lets you say how long a task stays locked, a lock which outlasts the handler is what stops the second
  delivery from being handed out at all.
- A BPMS which cannot name its deliveries keeps the old behaviour. VanillaBP needs an identity which stays the
  same across a redelivery, and an adapter which has none reports nothing. Camunda 7 on your application's
  datasource is the case where none is needed: it delivers tasks inside your transaction, so a redelivery there
  proves that nothing was committed. What each adapter reports as that identity:

  | BPMS | Identity of a delivery |
  |---|---|
  | Camunda 7 | none while the engine shares your datasource, and none is needed there. On an engine datasource of its own, the id of the job at hand - [its wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Transactional-behavior) says what that mode still leaves to you |
  | Camunda 8 | the job key, which is stable across every redelivery of that job and unique within one cluster |
  | Process-Engine-API | the task id the engine reports |

Without a store nothing is remembered either. An application whose aggregates live in a persistence VanillaBP
brings no store for gets one WARNING at startup naming both ways out, a `TaskDeliveryLog` bean of its own or the
switch above, and behaves as it did before this existed.

## Parameters

Beside the workflow aggregate (matched by type, no annotation) these parameter annotations are bound per invocation:

| Annotation | Type | Value |
|---|---|---|
| `@TaskParam("name")` | see [below](#what-a-taskparam-may-be-declared-as) | a local variable mapped in the BPMN (input mapping) |
| `@TaskId` | `String` | the BPMS-side ID of this task instance |
| `@TaskEvent` | `TaskEvent.Event` | the event processed (`CREATED` on delivery, `CANCELED` when the open task's activity is canceled, see below) |
| `@MultiInstanceIndex("element")` | `int` | the current index of the multi-instance iteration |
| `@MultiInstanceTotal("element")` | `int` | the total number of iterations |
| `@MultiInstanceElement("element")` | any | the current element (alternatively via `resolverBean`) |

### What a `@TaskParam` is for

A `@TaskParam` reads what the BPMS GENERATED on this path through the model: the target of an input or output
mapping, the result variable of a script or of a called decision. It is not a second way to read your workflow
aggregate, which your method already holds. Most applications need none of it, and it can never be ruled out
either, because a model may produce a value the application has to see.

VanillaBP reads the names off your annotations while it wires your application and tells the adapters. A BPMS
which ships a variable payload with every delivery then asks for exactly those variables and nothing else: on
Camunda 8 the worker names them when it subscribes, on the Process-Engine-API adapter the task subscription does.
Camunda 7 needs none of it - the engine runs in your JVM and reads a variable from its own database the moment
your method touches it.

Two things follow. Nothing has to be configured: the list follows your code, so adding a parameter to a method is
all it takes for its variable to travel, whether or not your BPMN model mentions the name. And the variable does
not have to be declared in the model at all - a value the workflow was started with reaches your method just as
well.

The resolver named by `@MultiInstanceElement(resolverBean = MyResolver.class)` is a component of your application (a Spring bean, a CDI bean) which nothing injects: VanillaBP asks the container for it while the task runs. That is all you have to do, on both platforms - on Quarkus the build keeps such a bean although nothing injects it, and it says while building when the class is no bean at all.

A method declaring a `@TaskId` parameter is an **asynchronous task**: it is *not* completed when the method returns. Complete it later via `ProcessService#completeTask(...)` using that ID. [(why)](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md#7-an-asynchronous-task-is-a-task-which-keeps-its-id)

### What a `@TaskParam` may be declared as

Declare the type your value has, and VanillaBP converts what the BPMS reported into it. A number reaches any other number type as long as the value survives the trip, and a value which would not survive ends the task with a message instead of arriving wrong. A text the BPMS carries reaches an enum as the name of its constant, and it reaches a `UUID`, a `java.time` value, a `java.util.Date` or a `java.util.TimeZone` as the value that text stands for. Those are the same texts your workflow aggregate is shared as, so a handler reads back what the aggregate wrote.

The list of types is a selection rather than a promise about the JDK, and a type you miss is worth an issue. Which types are carried, what text each of them travels as and which ones are refused is the section [What a `@TaskParam` may be declared as](https://github.com/vanillabp/adapter-platform-integration/blob/main/migration-adapter/README.md#what-a-taskparam-may-be-declared-as-valueconversion) of the migration adapter.

Where nothing in that list fits, declare a `String` and read the text in your own code. A type of your own is refused: a BPMS carries plain values, and what one of your types means is yours to build.

Two declarations are named while your application starts, and you say once that you know what you are doing. One is a type an adapter reports its BPMS hands back as something else. The other names no type at all: `@TaskParam Object` gets a `BigDecimal` from Camunda 7 and a `Double` from Camunda 8, so it is yours to cover with tests. The key and the whole rule are on [Which types may travel](Workflow-aggregates#which-types-may-travel).

## Completing and canceling asynchronous tasks

Business code completes an open asynchronous task with `processService.completeTask(aggregate, taskId)` or cancels it with `processService.cancelTask(aggregate, taskId, bpmnErrorCode)` (the error code routes the workflow through an error boundary event). Rules:

- **Call within a transaction** (same rule as `startWorkflow`): the aggregate is saved, and the actual completion runs AFTER your commit (transaction-outbox pattern), so a rollback takes the completion with it. That is the same on every BPMS, an embedded engine included.
- **The BPMS holding the task is located automatically:** VanillaBP usually knows the answer without asking anybody. The record it wrote when your handler ran names the BPMS which delivered that task, so a `completeTask` reads it and routes there, see [The record also says which BPMS holds the task](#the-record-also-says-which-bpms-holds-the-task). Where no record answers, it probes the prioritized adapters in order, which is the basis of the [migration feature](BPMS-migration) (an old and a new BPMS may both be configured, and the one knowing the task executes the operation). Successful probes are cached, so repeated operations on the same workflow skip the walk. If a probed BPMS is temporarily unreachable, the call retries shortly and then fails, rather than trying the next BPMS: the unreachable one may be exactly the one holding the task. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#4-an-adapter-answers-the-election-only-for-its-own-scope) What an adapter ANSWERS can still be a guess where its BPMS cannot be asked at all, and [which configurations those are](BPMS-migration#adapters-which-can-only-guess) is written down with the migration feature, because that is where it decides something.
- **Unknown task:** if no BPMS knows the task ID, a `TaskNotFoundException` explains the likely causes (wrong/outdated ID, workflow terminated).
- **Already completed:** the operation is a no-op logged as a warning, so calling `completeTask` twice (e.g. after a retry) is safe. VanillaBP writes into the record that it completed the task, so the second call is answered from there, with the same warning and without asking a BPMS.

The word cancel needs a note here, because BPMN reserves it for something else. `cancelTask` and
`cancelUserTask` complete the task by sending a BPMN error, so the workflow leaves the task through an error
boundary event and carries on from there. BPMN's cancel event belongs to a transaction subprocess and to
nothing else, and VanillaBP touches neither, which each adapter's *Deviations* page says in its own words. The
third place the word turns up is
[`WorkflowEnd.Kind.CANCELED`](Starting-workflows#this-cancel-is-not-bpmns-cancel-event), where it means a
workflow which ended without reaching an end event.

`@TaskEvent` parameters deliver lifecycle events: every delivery of the task itself is `CREATED`. When the open task's activity is CANCELED by the workflow (interrupting boundary event, process termination), methods subscribing to `CANCELED` (or `ALL`) are invoked once more with that event. Methods without a `@TaskEvent` parameter never see cancellations.

**When the event arrives.** An embedded engine such as Camunda 7 reports the cancellation of each element itself, out of the transaction which cancels it, so your method is called the moment the workflow moves on. A remote BPMS usually cannot say that, and VanillaBP works the cancellation out instead. Two moments do it:

- **the workflow ended.** VanillaBP knows every task of that workflow which your application still owes an answer for, and a workflow which ended owes none. All of them reach your method as `CANCELED`, and then your `@WorkflowEnded` method runs. Which kind of end it was plays no part: a terminate end event ends a Camunda 8 instance as *completed* while taking an open task with it.
- **the next job of that workflow.** Whenever the BPMS hands your application a job, VanillaBP asks it about the other tasks it believes are open in the same workflow and reports the ones the engine does not have any more. Ten per wake-up, oldest first; the rest wait for the next one.

What that does not catch: a workflow which walks into a timer or a message wait after the boundary event produces no job, so nothing wakes your application up and the cancellation waits. It arrives at the next job of that workflow, at the end of the workflow, or at your next call naming the task, whichever comes first.

Whatever reports the cancellation, VanillaBP writes into the record of that task that it is over, so nothing reports it twice and nothing keeps showing it as waiting.

The check is on by default and only affects methods which asked for the event. Switch it off where you do not want the new calls:

```yaml
vanillabp:
  delivery:
    check-open-tasks-on-delivery: false   # default: true
    max-open-tasks-checked: 10            # the default: probes per job of one workflow
```

Both are overridable per workflow module, per workflow and per task, the way `max-task-age` is. A method which reads a `@TaskParam` or a multi-instance value gets those values as `null` in a cancellation VanillaBP worked out itself, because the element is gone by then - your application is told at startup which of its methods that is.

## Two task events, and the life cycle BPMN describes

BPMN is more precise here than anything on the market. It gives an activity eleven states, ready and
active at the start, completing and completed at the end, compensating and compensated for the undoing,
and a few more for the ways an activity fails or is taken away. Supporting that life cycle is what the
specification demands of a tool claiming execution conformance.

No BPMS we adapt reports it. Camunda 7 knows three moments a listener can sit on, `start`, `end` and
`take`. Camunda 8 knows five on a user task listener, `creating`, `assigning`, `updating`, `completing`
and `canceling`. The two sets are not the same set, and neither of them is the eleven states.

`TaskEvent.Event` therefore has two values and keeps them. A wider enum would need one meaning on every
BPMS, and there is none to be had: a value no BPMS fires never arrives, and a value two of them fire at
different moments is worse than no value at all. `CREATED` is the delivery of the task, whichever moment
the model picked for it. `CANCELED` is the element going away. Which moment a method wants is a question
the model answers, with one listener per moment and one method per listener.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md#26-a-served-listener-is-told-when-its-element-is-canceled-through-the-listener-the-engine-already-fires)
[(and why on Camunda 8)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#33-a-cancel-listener-on-the-element-is-nothing-the-cluster-takes-so-a-served-listener-hears-created-again)

What VanillaBP does keep a state for is the delivery, which is a different thing from the state of an
element in the model: the [record](#a-repeated-delivery-does-not-run-your-handler-again) written per
delivery says what was processed and what is over, and a task nobody can answer for any more is closed
in it. That state is ours to promise, and it means the same on every BPMS.

## An open task and how old it is

A task whose handler declares `@TaskId` is not completed when the method returns, so from the BPMS' point of view it
stays open until your code calls `completeTask` or `cancelTask`. That is the intended shape for anything waiting on
the outside world, and it is also the one shape in which a workflow can wait forever without anybody noticing: the
BPMS keeps the task, VanillaBP keeps answering its redeliveries from the record it wrote when the handler ran, and no
part of that ever asks whether the completion is still coming.

VanillaBP therefore knows how old an open task is. The record of the delivery carries the moment the handler ran, and
the distance between that moment and now is how long your application has owed the task its completion.
`vanillabp.delivery.max-task-age` says how long that may be:

```yaml
vanillabp:
  delivery:
    max-task-age: P30D          # the default
```

Thirty days by default, and reporting only. An asynchronous task waiting for a person or for a partner may
legitimately run for weeks, so a default which failed such a task would be worse than the leak it looks for, while a
default which never fires would leave the leak invisible. The report is one WARNING per task, naming the workflow
module, the process, the workflow aggregate and the age, and it is written once per task rather than once per time the
BPMS asks about it again. Set the value to `0` where your tasks have no upper bound and you would rather not be told.

**The window right after an upgrade, and how you see it close.** The record is what makes this work, and a task which
was already open before your application first ran has none: its next delivery runs your handler a second time, exactly
as VanillaBP 1 did for every delivery. Nothing can be repaired there, because a record would have to claim your handler
ran, and a task the BPMS is holding may equally belong to a handler which crashed halfway. So keep the guards your
handlers had in version 1 until the window is closed, and the startup tells you when it is: where the BPMS holds tasks
open which VanillaBP has no record of, it says so once per BPMN process, with the number. The number falls to zero as
each of those tasks is delivered once.

**One age is a lower bound rather than the truth, and the message says so.** A task which was already open when you
stopped the application to upgrade it has no record: VanillaBP writes one at the first redelivery afterwards, so the
distance it can measure starts there and not when the task was really created. Where the adapter can tell that the
workflow was already running before the version you deployed, the report says "at least" and why. It is the honest
number rather than the exact one, and it errs the useful way: a lower bound past the maximum is still reported,
because the truth is only larger.

The setting may be narrowed where the general answer does not fit, and the most specific value wins:

```yaml
vanillabp:
  delivery:
    max-task-age: P30D
  workflow-modules:
    loan-approval:
      delivery:
        max-task-age: P90D                   # this module waits for banks
      workflows:
        LoanApproval:
          tasks:
            awaitSignature:
              delivery:
                max-task-age: P180D          # and this one task waits for a signature
```

What happens beyond the report is the BPMS' business, because only some of them have somewhere better to put it than
a log. Where a BPMS holds the task as something an operator already watches, its adapter can turn an overdue task
into a finding there and offers a setting for it; where it does not, the report is all that happens. Which of the
two your BPMS is, and what to configure, is on [your adapter's](BPMS-adapters) wiki.

There is deliberately no callback into your application about an open task. An application which knows the task is
obsolete has `cancelTask`, which works on every BPMS; one which lost track of the task could not answer a liveness
question truthfully anyway.

The record answering those redeliveries is kept while they keep coming. Each redelivery moves the moment the record
was last seen, `vanillabp.delivery.retention` counts from there, and the period only starts to run once nobody hands
the task out any more. A task open for months therefore keeps the record which answers it. The moment the handler
ran is a second timestamp which never moves, and the age above is measured from that one.

Refreshing is not a write per redelivery. The keys are collected and written in one go by the background run which
also deletes expired records, so a process dying in between costs at most one round of refreshments, and a record
needs a whole retention period without a single one before it is deleted.

## User tasks

`@WorkflowTask` methods may also be wired to BPMN USER tasks, as optional notification handlers: the method is invoked when the task is CREATED (e.g. to send an email or feed an own task list) and receives the task's ID via `@TaskId`, the handle for completing or canceling the task later:

```java
@WorkflowTask(taskDefinition = "approveRequest")
public void approveRequestCreated(final Ride ride, @TaskId final String taskId,
        @TaskEvent final TaskEvent.Event event) {
    // CREATED: notify the assignee; CANCELED: clean up the own task list
}
```

- **Task definition by convention:** which BPMN attribute of a user task carries the task definition is BPMS-specific (typically the form reference), see [your adapter's wiki](BPMS-adapters).
- **A method or a line:** a user task needs a `@WorkflowTask` method like every other task, or the line which says that something else serves it, a form in a task list say (e.g. the VanillaBP Business Cockpit): [a task something else serves](#a-task-something-else-serves). Without either the start ends, as it did in version 1.
- **Never completes on return:** business code completes the task with `processService.completeUserTask(aggregate, taskId)` or cancels it by BPMN error with `cancelUserTask(aggregate, taskId, errorCode)`. The rules are those of completing asynchronous tasks (transaction required, BPMS located by probing, `TaskNotFoundException`, idempotent no-op if already completed).
- **Do not throw `TaskException` in notification handlers.** There is nothing to complete by BPMN error at creation or cancellation time, so use `cancelUserTask` instead.

## Wiring validation at startup

A process called by a call activity on the same workflow aggregate continues the same business case, so it reaches the same aggregate - VanillaBP makes sure of that on every BPMS, whatever the engine does on its own (Camunda 7 needs help there, see its [adapter's wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki)). A called process with an aggregate of ITS own is a different story: it gets its own identity, which is the "reuse" case of the SPI documentation.

One workflow aggregate has one `ProcessService`, so exactly one BPMN process is the one `startWorkflow` starts: the `bpmnProcess` of its workflow service. Further processes working on the same aggregate (the classic case is a process called by a call activity) belong into `secondaryBpmnProcesses` of that class, and their handlers may live in classes of their own as long as those declare the same `bpmnProcess`. Two classes of one aggregate declaring DIFFERENT processes are reported while the application starts (Quarkus: while it is built) rather than decided by the order classes were found in. The same holds for one process declared by classes of two aggregates, see [a process belongs to one workflow aggregate](#a-process-belongs-to-one-workflow-aggregate).

A task of a called process belongs to the called process, not to the process at the top which the aggregate was started with. VanillaBP finds its `@WorkflowTask` method under the id of the called process. A `version` on the method is matched against the versions of the called process too, and a `version` on the `@BpmnProcess` in `secondaryBpmnProcesses` is the range the method inherits there.

`@WorkflowService` is `@Inherited`, so a class extending an annotated class is a workflow service too, and the class VanillaBP works with is the one you extended it into. Its own handler methods and the ones it inherited both serve the process, its own simple name is the BPMN process id where the annotation names none, and on Quarkus the JAR it sits in decides its [workflow module](Workflow-modules-in-Quarkus#a-shared-base-class-does-not-move-your-workflow-module). Both platforms read it that way. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#32-the-workflow-service-is-the-class-which-serves-not-the-class-which-declares)

Put the declaration on an abstract base class when several classes are meant to share it. Two subclasses of one base which names no `bpmnProcess` would each name their process after themselves, which is two processes for one aggregate, so name the `bpmnProcess` on the base where they are meant to serve one process. And a class inheriting the declaration has to be a bean of its own, since VanillaBP asks the container for an instance of exactly that class.

On every start VanillaBP validates both directions: every executable BPMN task has a matching `@WorkflowTask` method (per BPMN process) or is [marked as served by something else](#a-task-something-else-serves), and every method matches a task of at least one BPMN process of its workflow module (a class may serve several processes via `secondaryBpmnProcesses`). Defects abort the start with a message naming the task, the process, the workflow module and the fix (e.g. the exact annotation to add). What gets validated are the processes a `@WorkflowService` class claims. A process none of them claims ends the start unless you mark it as somebody else's, see [below](#a-process-somebody-else-serves). For non-first-priority adapters the `deployment-failure: warn` policy applies (see the platform integration pages).

The start also fails when a task has to stay open but is modelled in a way that completes it as soon as your method returns. Which modelling that is depends on the BPMS, so the message names the attribute to change and your [adapter's wiki](BPMS-adapters) describes the convention. Learning this while the application starts is the point: a task which cannot stay open would otherwise show up as an incident on a live workflow.

### A process belongs to one workflow aggregate

Within one workflow module, a BPMN process belongs to exactly one workflow aggregate. Classes of different aggregates must not declare the same process, neither as `bpmnProcess` nor in `secondaryBpmnProcesses`. If they do, the start stops (Quarkus: the build stops). The message names both classes, both aggregates and how each of them declares the process.

The reason is the order of the classes. If both were allowed, the class found first would decide which aggregate the tasks of the process load, and whether the process is a workflow of its own or a step of another one. A step has no start and no end of its own (see [Starting workflows](Starting-workflows#a-called-process-is-part-of-the-workflow)), so this order would decide whether your `@WorkflowEnded` method runs. Version 1 logged a warning here and kept the class it found first.

So decide what the process is:

- **A workflow of its own.** Only classes of its own aggregate declare it. Remove it from `secondaryBpmnProcesses` of the other class. A call activity in the other workflow may still call it. But then the call is a matter of your BPMS: the data the called workflow gets are set up by the mappings of the call activity in your BPMS, not by VanillaBP. Two separate workflows are usually better started and synchronised by messages (see [Message correlation](Message-correlation)). Then the contract between them lives in your business code and not in the BPMN.
- **A step of another workflow.** Only the class of that workflow lists it in `secondaryBpmnProcesses`. No class of another aggregate declares it.
- **A step of two workflows.** That is not possible, since a step works on the aggregate of its workflow. Give the second workflow a copy of the process with a BPMN process id of its own, or make the process a workflow of its own.

Classes of one aggregate may still share a process. Their handlers are merged. The same id in another workflow module is another process. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#125-a-bpmn-process-belongs-to-exactly-one-workflow-aggregate)

### A task something else serves

Every task of a process your application claims needs a `@WorkflowTask` method. A user task does, a listener does, and so does any other task your BPMS hands over. Sometimes that is not what you want: a person works a user task off in a task list and nothing in your code has anything to do with it, or a worker you run beside the application answers a job. Then you say so, and the start lets the task pass:

```yaml
vanillabp:
  workflow-modules:
    loan-approval:
      workflows:
        LoanApproval:
          tasks:
            Activity_ReviewByHand:          # the element id
              implemented-externally: true
            audit-log:                      # or the task definition
              implemented-externally: true
```

A task is named by its element id or by its task definition, and both work. Where both are written, the element id wins. The element id of a user task also covers every listener on it which no method serves, and a listener with a method keeps it. A listener has to be named by its own task definition where only the listener is served elsewhere, since the element id would mark the user task as well.

The message which ends a start over a task nothing serves hands you the line to copy. A task definition with a dot or a colon in it, a Camunda 8 job type like `io.camunda:http-json:1` for example, cannot stand in a property key as it is. Spring Boot keeps such a key in brackets, Quarkus in quotes, and a colon needs a backslash in a `.properties` file on both. So the message writes such a line once per platform:

```properties
# Spring Boot
vanillabp.workflow-modules.loan-approval.workflows.LoanApproval.tasks[io.camunda\:http-json\:1].implemented-externally=true
# Quarkus
vanillabp.workflow-modules.loan-approval.workflows.LoanApproval.tasks."io.camunda\:http-json\:1".implemented-externally=true
```

Three more rules:

- **A method and a line at the task end the start.** The method would answer the task and so would whatever the line stands for. Remove one of them.
- **A line above the task covers only the tasks without a method.** Written for the workflow, the workflow module or the application, the line marks every task below it which has no method, and a task with a method keeps it without a word. One line for a workflow whose user tasks a task list works off is enough, and its service tasks keep their methods. A line at the task saying `false` takes a single task back out.
- **A line no model needs is a warning.** Once the workflow module is deployed, VanillaBP holds every such line against the tasks of the models it deployed and names the ones which match nothing, so a list of names does not go out of date without anybody noticing. A line for a workflow or a workflow module which covers no task without a method is named as well. Versions your BPMS still holds are not asked, and neither are their user tasks: nobody can change those models any more.
- **The line may name one adapter.** Two adapters of a [BPMS migration](BPMS-migration) may disagree about a task, because one BPMS has a connector for it and the other has not. Write the line below `adapters.<id>` of the task then. The key knows every level a setting may be written at, see [the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at), and a line above the task covers the tasks without a method only.

### A process somebody else serves

A BPMN file is deployed as a whole, so every executable process it declares reaches the BPMS, whether or not your application serves it. That is normal: a modeller draws a called process next to the calling one, and a process which moved out of an application often leaves its model behind in the file.

The start cannot tell such a process from a workflow service you forgot, so it ends and names each process no `@WorkflowService` class claims, with its file. Version 1 ended the start here as well. You answer in one of two ways. Where your application serves the process, write the `@WorkflowService` class for it. Where somebody else serves it, say so:

```properties
vanillabp.workflow-modules.<module>.workflows.<process>.implemented-externally=true
```

The line may name one adapter, below `adapters.<id>` of the workflow, which marks the process for that adapter only. A line at the workflow module or for the whole application does not mark a process.

A marked process goes to the BPMS with its file and VanillaBP leaves it alone. The adapter writes nothing into its model except what the whole file needs, the prefix of `use-prefix` say. No worker, subscription or listener serves it, and no check of the adapter ends the start or warns about it. A workflow of that process stops at its first task until whatever serves it takes the task. What the process still has to get right is whatever its BPMS demands of an executable process: on Camunda 8, for example, the cluster rejects the whole file over a message which carries no correlation key, and VanillaBP writes that key only for a process your application claims.

A process somebody else deployed into the same BPMS, without your files, is not touched at all.

A process called by a call activity counts as yours when a workflow service declares it, in `secondaryBpmnProcesses` of the workflow service of the caller for example.

The refusal is also what a forgotten `@WorkflowService` looks like: a class which is no bean, because its profile is not active or nothing scanned its package, leaves its process claimed by nobody. The [Spring Boot](Workflow-modules-in-Spring-Boot) and [Quarkus](Workflow-modules-in-Quarkus) pages describe what keeps a workflow service from becoming a bean.

On Spring Boot the refusal names the class itself. A start which refuses a process reads the class files of the workflow module and names every class which carries `@WorkflowService` for that process without being a bean, together with the ways to make it one: a bean-defining annotation such as `@Service`, a `@Bean` method, or the auto-configuration of the workflow module the class belongs to. It also says the other reading, because the start cannot tell the two apart: the class may belong to a profile which is not active or to another application on the same classpath. A healthy start reads no class files at all.

On Quarkus the same case never reaches a start. The build knows its bean set, so a class carrying `@WorkflowService` which no bean satisfies fails the build naming the class.

## A handler method VanillaBP does not see

Two ways of writing a handler method make it invisible, and both look right in your editor. VanillaBP reads the *public* methods of your workflow service class, so a `protected`, package private or private `@WorkflowTask` method is not among them:

```java
@WorkflowTask
protected void processPayment(final Ride ride) {   // never wired
```

And Java never inherits a method annotation, so a method overriding an annotated one takes the handler with it unless it repeats the annotation:

```java
public abstract class RideHandlers {
    @WorkflowTask
    public void processPayment(final Ride ride) { ... }
}

public class TaxiRide extends RideHandlers {
    @Override
    public void processPayment(final Ride ride) { ... }   // the handler is gone
}
```

VanillaBP names both while the application starts, with the method and the class it is declared in, because the wiring validation would otherwise ask you for a method you can point at in your own source. What it will not do is call such a method anyway: reflection could, and then the visibility of your methods would stop being your decision. Make the method public, or repeat the annotation on the override.

## BPMS specifics

How a BPMN task names its task definition, how tasks are delivered and retried, and whether the BPMS reports a
cancellation itself or VanillaBP has to work it out is a property of the BPMS. Each [adapter](BPMS-adapters) documents it on its own *Configuration*
page, and what it cannot deliver on its *Deviations* page:

1. *Camunda 7* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration#the-bpmn-model-for-camunda-7)
1. *Camunda 8* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#the-bpmn-model-for-camunda-8)
1. *bpm-crafters Process-Engine-API* — [Learn more...](https://github.com/vanillabp/process-engine-api-adapter/wiki/Configuration#the-bpmn-model-for-this-adapter)

## Versions of a process

A BPMN model changes over time, and a change may be one older workflows cannot follow. `@WorkflowTask(version = ...)`
tells VanillaBP which versions of the process a method serves, so both can run side by side while the old workflows
finish [(why)](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md#5-a-method-serves-a-version-range-of-a-deployed-process-not-a-business-version):

```java
@WorkflowTask(taskDefinition = "chargeCreditCard", version = "<10")
public void chargeCreditCardUpToTen(final Ride ride) { ... }

@WorkflowTask(taskDefinition = "chargeCreditCard", version = ">=10")
public void chargeCreditCard(final Ride ride) { ... }
```

The version is the version of the deployed process **definition** as the BPMS counts it, not a version your
application invents: Camunda 7 and Camunda 8 both count integers upwards per BPMN process id, and the workflow keeps
running on the version it was started with. Instead of that number a boundary may name a **version tag** the model
carries, which is where a release name usually lives. What the attribute is called is the BPMS' own business and is
documented on [your adapter's](BPMS-adapters) *Configuration* page:

| Specification | Serves |
|---|---|
| missing or `*` | every version |
| `3` | version 3 |
| `release-2024` | every version tagged `release-2024` |
| `1-3`, `v1.0..v2.0` | a range, both boundaries included |
| `<3`, `<=3`, `>3`, `>=3` | open ended, the boundary excluded respectively included |

Ranges accept `..` as well as `-` as their separator; a boundary naming a tag which contains a `-` has to use `..`,
otherwise there is no telling a range from a tag. "Greater" and "less" mean the deployment order, which for a BPMS
counting versions upwards is the numeric order.

Several methods may serve one BPMN task as long as their versions do not overlap. Overlapping specifications are a
mistake VanillaBP reports when the application starts, naming both methods, and where no method serves the version of
a delivered task, the delivery fails with a message naming that version. The same attribute exists on
[`@WorkflowStartedByBpms` and `@WorkflowEnded`](Starting-workflows) and means the same there.

### The version your start deploys

When your application starts, it deploys its model, and the BPMS gives that model a version. Every task of that
model needs a method whose range covers this version. Where no method of a task covers it, the start ends:

```
Version '1' of BPMN process 'loan_approval' (workflow module 'loan-approval') is the version adapter 'camunda7'
deployed during this start. Some of its elements are served by NO method of this application in this version:
  - task 'ServiceTask_AssessRisk' (task definition 'assessRisk'): method
    'blueprint.workflowmodule.loanapproval.WorkflowTaskHandler#assessRiskAutomatically' (version '>1'), which does
    not cover version '1'.
Every workflow started on this version would stop at such a task with an incident.
Do one of these:
  - widen the version range of the method so it covers version '1', e.g. version = ">=1".
  - add a method with the same annotation for version '1'.
  - deploy the model the method serves.
```

An extension can ask for the same check for its own annotation, for example for a details provider of the Business
Cockpit. Then the message also lists an element of that extension, with the annotation, the method, the extension and
the range, and one more sentence says what the gap means for the extension:

```
  - element 'Activity_Review' (also matched by 'reviewForm'): @UserTaskDetailsProvider method
    'blueprint.LoanApprovalDetails#review' of extension 'business-cockpit' (version '>1'), which does not cover
    version '1'.
For @UserTaskDetailsProvider of extension 'business-cockpit': It finds no method to call for such an element and goes
on without one.
```

The fix is the same as for a task. An element which no method of the extension serves at all is not part of the
check.

Without this check the start would go on, and every workflow would stop at that task. The check that every task has
a method runs before the deployment, when the version is not known yet. So the ranges are asked right after the
deployment, against the version each adapter's BPMS reported.

It is always the version this start deployed which counts, also during a rolling deployment where another node has
deployed a newer model already. A task which somebody else serves (see
[a task something else serves](#a-task-something-else-serves)) needs no method here either. A method which serves no
version at all is a different finding and only a warning, see [the versions your BPMS still holds](#the-versions-your-bpms-still-holds). [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#126-the-version-a-start-deployed-needs-a-method-for-every-one-of-its-tasks)

### One class per generation of the model

Where a change is big enough that a whole class of handlers belongs to the old model, say it once on the process
instead of on every method. `@BpmnProcess(version = ...)` is the fallback of all three method annotations: a method
naming no version of its own serves the range of the process it was declared with. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#20-a-version-range-belongs-to-a-method-or-to-a-whole-workflow-service-class)

```java
@WorkflowService(
        workflowAggregateClass = Ride.class,
        bpmnProcess = @BpmnProcess(bpmnProcessId = "taxi_ride", version = "<10"))
public class TaxiRideUpToTen {

  @WorkflowTask                      // serves versions below 10
  public void chargeCreditCard(final Ride ride) { ... }

  @WorkflowTask(version = "5-7")     // its own range, which the class does not narrow
  public void issueReceipt(final Ride ride) { ... }

}
```

A method naming its own range keeps it word by word, even where it reaches outside the range of the class. The two are
not intersected, because a range you cannot read off the annotation in front of you is worse than one repeated. Which
declaration applies is decided by the process a delivery came from: a class declares one `bpmnProcess` plus any number
of `secondaryBpmnProcesses`, each with a version of its own, and one method may serve elements of both.

Two classes may declare the same process, which is what this is for - one per generation. They boot as long as their
ranges are disjoint; overlapping ranges end the start naming both classes and both declarations. Which process
`startWorkflow` starts is unaffected: that is the primary declaration, and there is still exactly one
`ProcessService` per workflow aggregate.

Mind the one surprise: a method which **inherits** a range is restricted like any other, so a BPMS which reports no
version reaches it no more than it reaches a method naming a range itself. Serving such a delivery needs a method
whose class names no version either. The message of a failed delivery says which declaration the range came from,
since the method it names carries no attribute at all.

### What this costs, and what a BPMS has to support

A specification made of numbers is compared to the version the BPMS reports with the task, so it costs nothing. A
specification naming a version TAG needs a BPMS which can be asked which version carries which tag: VanillaBP asks
once per process while the application starts (after the deployment, so a tag deployed by this very start is
included) and caches the answer. It asks again only for a version it has never seen, which is what happens during a
rolling deployment when another node has already deployed a newer version.

| BPMS | Version | Version tags |
|---|---|---|
| Camunda 7 | yes, with every task, start and end | yes |
| Camunda 8 | yes, with every job | yes, read from the cluster |
| bpm-crafters Process-Engine-API | no | only the tag of the current task, where the engine behind the API supplies it |

An application whose methods carry no `version` is unaffected by all of this: the default `*` serves every version,
reported or not. A BPMS reporting NO version reaches methods specified that way only. A method naming versions stays
unused there, and if every method of a task names versions, the delivery fails with a message saying so. Whether a
version nobody reported lies within `1-3` cannot be answered, and deciding it by the order the methods happen to be
reflected in would differ between two starts of the same application. An adapter which cannot report a version is
still a complete adapter; combining it with version ranges is what does not work.

A BPMS which keeps no catalog of its versions says so while your application starts, and the start then names the
methods a delivery of that BPMS can never reach. On the Process-Engine-API that is every method whose `version` is a
number or a range: the tag of the current task is all a delivery carries, so `version = "release-2024"` still works
and `version = ">2"` never does. You get one warning per BPMN process, naming the methods, and your application keeps
running. A method named there can be the right one on another BPMS of your `prioritized-adapters`, and it runs there.

### The versions your BPMS still holds

Your BPMS keeps every version of a process it was ever given, and workflows keep running on them, while your
application only brings its newest model with it. On every start VanillaBP therefore looks at the versions still
deployed, reads the models of the older ones and tells you which of their task definitions no method of yours serves
any more [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#15-the-check-of-the-versions-a-bpms-still-holds-is-driven-by-the-core):

```
WARN  Version '1' of BPMN process 'TaxiRide' (workflow module 'taxi-ride') is still deployed at adapter
      'camunda7' and its task definition(s) 'chargeCreditCard' are served by NO @WorkflowTask method of this
      application, no workflow runs on it right now. Add a @WorkflowTask method whose version range covers
      version '1', or declare that version obsolete by adding e.g. '1' to
      'vanillabp.adapters.camunda7.outfaded-versions'.
```

Where workflows still run on that version the same finding is reported as an error, naming how many: each of them
will fail with an incident at its next task nobody serves. A method kept for an older version needs no task in your
current model, which is exactly what its version range says, and the start does not complain about it.

The same reading covers the start events your BPMS fires on its own. For a BPMN process id you declare without
deploying a model for it, nothing wires the model this start could judge a `@WorkflowStartedByBpms` method against,
so VanillaBP asks your BPMS for the start events of the versions it still holds under that id: a method naming a
start event none of them has, and a declaration whose held versions start on their own nowhere at all, are both
named while the application starts rather than never. Both are warnings naming the versions they were read from,
because the models they were read from are ones nobody can change any more, and where one of them cannot be read
nothing is said at all.

A method whose version range matches no version your BPMS holds is reported too, for all three annotations carrying
the attribute. It never runs, and the message names what it names ("held: 1, 2, 3"), so a typo, a version deleted
from the BPMS and code shipped before its model all become visible at the start rather than never. "Your BPMS holds"
counts every process the method is registered for, which is what makes the next section work.

While those models are being read, VanillaBP asks two more things about them. Both answers land in the block a
start [says about itself](Observability#what-a-start-says-about-itself) rather than in a paragraph of their own.

A held version may declare a message name or a signal name that no model of this deployment declares any more, which
is what renaming a message leaves behind. The workflows on that version wait at their event for something nothing
sends, and nothing else could tell you: the name lives in a model your BPMS holds and in no file of your
application. The line names the name, the version and how many workflows are on it, and it says to look rather than
what to write - a rename whose old workflows you finished by hand looks exactly like a rename nobody finished. A
version nobody is on says nothing, because nothing waits there.

A held version may also iterate without naming the value of a round, where a method serving that version reads its
`@MultiInstanceElement` item. While a model is deployed your adapter refuses that pairing, because the parameter
would be `null` and nothing would say why; a version your BPMS only still holds is never deployed again, so nobody
asked, and your methods serve it all the same. The way out is on the side of the code: narrow the version range of
the method and add one for the old version which reads the index and the total only. Where your adapter does not
read the shape of a held model, nothing is said at all.

### Renaming a BPMN process

Renaming the process id is the one change to a model which reaches into your BPMS: the old id stays there with all
its versions and with the workflows still running on them, while your application brings only the new name. Declaring
the old id as a secondary process of the same class keeps those workflows served by your methods, and everything on
this page then applies to both ids. [Renaming a BPMN process](Renaming-a-BPMN-process) is the recipe, including the
one trap - each process id is counted from 1 by itself, so the versions of the two ids are different models with the
same numbers.

### Declaring versions obsolete

Sooner or later an old version is one you do not want to serve any more. Name it, and VanillaBP stops asking for it:

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      workflows:
        TaxiRide:
          adapters:
            camunda7:
              outfaded-versions:
                - "<4"          # every version older than 4
```

The specifications use the grammar of the `version` attribute above, several of them are a union, and the key is
adapter-scoped like every other one: it can sit at the workflow, the workflow module or the adapter. That it belongs
to ONE adapter is not a formality - every BPMS counts its own versions, so during a [BPMS migration](BPMS-migration)
the old BPMS fades its versions out while the new one runs the current model.

Two things VanillaBP insists on:

- **The version your start deploys can never be faded out.** A specification covering it is a configuration error and
  the application does not start, because the process would be left without a served version.
- **Workflows still running on a faded-out version are reported as an error**, naming how many. Set
  `vanillabp.adapters.<id>.outfaded-versions-in-use: FAIL` if you would rather have the application not start at all
  than have those workflows walk into an incident. The default is `LOG`: whether living with old workflows or with an
  application which refuses to start is the smaller evil is your call, not VanillaBP's.

Where a BPMS cannot answer - it counts no versions, or it no longer holds the one being asked about - VanillaBP says
so once per process and carries on. The check is off there, and outfading still applies.

## Task-scoped adapter configuration

An adapter setting may be written for a single task. A job timeout of a remote BPMS is the usual case: the adapter sets one for every task, and the task which must not sit that long before the BPMS hands it out again gets its own.

```yaml
vanillabp:
  adapters:
    my-bpms:
      job-timeout: PT5M                    # adapter level (base)
  workflow-modules:
    loan-approval:
      workflows:
        RiskAssessment:
          tasks:
            scoreApplicant:
              adapters:
                my-bpms:
                  job-timeout: PT30S       # task level (most specific)
```

The task is the most specific place such a key can stand at. What stands above it is the same for every setting and is written out in one place: [the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at). See [your adapter's wiki](BPMS-adapters) for its available keys.
