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

- **Call within a transaction:** on remote BPMS the actual correlation runs AFTER your commit (transaction-outbox pattern), so a rollback takes it with it. On an embedded BPMS the correlation joins your transaction directly.
- **The BPMS running the workflow is located automatically** by probing the prioritized adapters (cached after the first successful lookup), so the [migration feature](BPMS-migration) applies to correlation, too.
- **Unknown workflow:** a guiding `WorkflowNotFoundException` explains the causes (never started, started elsewhere, already ended) and points to `startWorkflowByMessage` if starting was intended. A workflow reported as completed makes correlating a warned no-op.
- The technical correlation key is the workflow aggregate's ID, so nothing has to be modelled for it (see the BPMS specifics below).

## Correlation ids: several occurrences of the same message

`correlateMessage(aggregate, messageName, correlationId)` disambiguates BETWEEN waiting occurrences of the same message within one workflow (e.g. one catch event per ordered item). Whether the BPMN model has to be prepared for it, and how the id is matched against the waiting occurrence, is BPMS-specific (see below).

## Idempotency

- **With a correlation id** the operation deduplicates: scheduling the same correlation twice is a no-op, and some BPMS additionally reject redelivered publishes engine-side.
- **Without one there is NO deduplication**, on purpose: the same message may legitimately arrive several times over a workflow's lifetime. As a consequence, a crash between dispatch and acknowledgement may correlate twice (at-least-once). Model catch events idempotently or use correlation ids where this matters.

## Starting a workflow by message

`startWorkflowByMessage(aggregate, messageName)` starts a workflow through its BPMN **message start event**. Start semantics apply: the highest-priority adapter starts, and at most one workflow is started per aggregate (idempotent like `startWorkflow`).

## BPMS specifics

Which technical mechanism carries the correlation, what has to be modelled for it and how correlation ids are
matched is documented on each [adapter's](BPMS-adapters) *Message correlation* page:

1. *Camunda 7* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Message-correlation)
1. *Camunda 8* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Message-correlation)
1. *bpm-crafters Process-Engine-API* — [Learn more...](https://github.com/vanillabp/process-engine-api-adapter/wiki/Message-correlation)
