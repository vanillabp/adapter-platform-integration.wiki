# Message correlation

BPMN message events connect a workflow to the outside world. VanillaBP's API is deliberately small: the **message's content never travels to the BPMS** — the workflow aggregate is the single source of truth. Incorporate any data of an incoming message into the aggregate first, then correlate; BPMN expressions read the aggregate, not message payloads.

## Correlating with a running workflow

```java
@Transactional
public void paymentReceived(final String rideId, final PaymentDetails payment) {
    final var ride = rides.findById(rideId).orElseThrow();
    ride.setPayment(payment.amount());               // aggregate = source of truth
    processService.correlateMessage(ride, "PaymentReceived");
}
```

- **Call within a transaction** — on remote BPMS the actual correlation runs AFTER your commit (transaction-outbox pattern); a rollback takes it with it. On Camunda 7 the correlation joins your transaction directly.
- **The BPMS running the instance is located automatically** by probing the prioritized adapters (cached after the first successful lookup) — the [migration feature](BPMS-migration) applies to correlation, too.
- **Unknown workflow:** a guiding `WorkflowNotFoundException` explains the causes (never started, started elsewhere, already ended) and points to `startWorkflowByMessage` if starting was intended. A workflow reported as completed makes correlating a warned no-op.
- The technical correlation key is the **workflow aggregate's ID** — no modelling gymnastics needed (see the per-BPMS notes below).

## Correlation ids: several occurrences of the same message

`correlateMessage(aggregate, messageName, correlationId)` disambiguates BETWEEN waiting occurrences of the same message within one workflow (e.g. one catch event per ordered item):

- **Camunda 7:** the receiving scope carries a LOCAL variable named `<primary bpmnProcessId>-<messageName>` holding the expected correlation id (the V1 convention); only executions whose variable matches receive the message.
- **Camunda 8:** the correlation id is used AS the message's correlation key — the model's `zeebe:subscription` must then reference the variable holding that id (the default wiring targets the aggregate ID, see below).

## Idempotency

- **With a correlation id** the operation deduplicates: scheduling the same correlation twice is a no-op, and Camunda 8 additionally rejects redelivered publishes engine-side (message id, within the message TTL).
- **Without one there is deliberately NO deduplication** — the same message may legitimately arrive multiple times over an instance's lifetime. Consequence: a crash between dispatch and acknowledgement may correlate twice (at-least-once); model catch events idempotently or use correlation ids where this matters.

## Starting a workflow by message

`startWorkflowByMessage(aggregate, messageName)` starts a workflow through its BPMN **message start event**. Start semantics apply: the highest-priority adapter starts, and at most one workflow is started per aggregate (idempotent like `startWorkflow`).

## Per-BPMS notes

- **Camunda 7:** correlation via the engine's message-correlation API (tenant = workflow module, business key = aggregate ID), entirely within your transaction — a rollback leaves the instance waiting.
- **Camunda 8:** the adapter **injects** the `zeebe:subscription` correlation-key expression `=<aggregate-ID variable>` into message subscriptions lacking one at deployment — message catch events work without manual model tweaks; an expression you model yourself stays untouched (V1 models deploy unchanged). Published messages are buffered by the engine (message TTL) — correlating slightly before the instance reaches the catch event is fine.
- **Process-Engine-API:** correlation via the Correlation API with the same key semantics; the API cannot transport execution modes for correlation commands or probe workflow existence — see the adapter's `GAPS.md` (relevant for multi-BPMS migration setups).
