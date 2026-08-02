# Workflow tasks

A method annotated with `@WorkflowTask` processes a BPMN task (service task, send task, ...). VanillaBP wires it to the task by convention (the method's name matches the BPMN task definition) or explicitly (`@WorkflowTask(taskDefinition = "...")` or `@WorkflowTask(id = "...")` for wiring by BPMN activity ID).

```java
@WorkflowTask
public void processPayment(final Ride ride) {
    // load nothing, save nothing: the aggregate is loaded before and saved after
    ride.setPaymentProcessed(true);
}
```

## The execution contract

Whenever the BPMS delivers a task, VanillaBP runs the handler within one transaction: the workflow aggregate is loaded by its ID, the method is invoked with bound parameters and the aggregate is saved. You never manage the transaction or persistence yourself - and the same contract applies on every BPMS adapter and platform.

## What happens when my handler throws?

There are exactly three outcomes:

| Handler behavior | Task | Aggregate changes | Use it for |
|---|---|---|---|
| returns normally | completed | committed | the regular case |
| throws `TaskException` | completed with a **BPMN error** (the exception's error code) | **committed** | expected business errors modeled as error boundary events in the BPMN |
| throws anything else | **not** completed | **rolled back** | unexpected technical failures - the BPMS' retry semantics apply |

Notes:

- `TaskException` is *not* a failure: the error code routes the workflow through an error boundary event, and everything the handler changed on the aggregate **is persisted**. (In VanillaBP 1 this required `@Transactional(noRollbackFor = TaskException.class)` on the service - in version 2 the transaction is managed by VanillaBP and this behavior is built in; do not add your own `@Transactional` to `@WorkflowTask` methods.)
- Any other exception rolls the transaction back - the aggregate stays untouched and the task remains open. What happens next is defined by the BPMS (typically a retry with the same task): see the adapter's documentation for its retry configuration. The contract "exception = retry, no partial state" is identical across all adapters.
- Handlers on remote BPMS (e.g. Camunda 8) may be invoked *at least once* - write them idempotently (key completion on aggregate state, not on call count).

## Parameters

Beside the workflow aggregate (matched by type, no annotation) these parameter annotations are bound per invocation:

| Annotation | Type | Value |
|---|---|---|
| `@TaskParam("name")` | any | a local variable mapped in the BPMN (input mapping) |
| `@TaskId` | `String` | the BPMS-side ID of this task instance |
| `@TaskEvent` | `TaskEvent.Event` | the event processed (`CREATED`; `CANCELED` arrives with the complete/cancel feature) |
| `@MultiInstanceIndex("element")` | `int` | the current index of the multi-instance iteration |
| `@MultiInstanceTotal("element")` | `int` | the total number of iterations |
| `@MultiInstanceElement("element")` | any | the current element (alternatively via `resolverBean`) |

A method declaring a `@TaskId` parameter is an **asynchronous task**: it is *not* completed when the method returns - complete it later via `ProcessService#completeTask(...)` using that ID.

## Wiring validation at startup

On every start VanillaBP validates both directions: every executable BPMN task has a matching `@WorkflowTask` method (per BPMN process), and every method matches a task of at least one BPMN process of its workflow module (a class may serve several processes via `secondaryBpmnProcesses`). Defects abort the start with a message naming the task, the process, the workflow module and the fix (e.g. the exact annotation to add). For non-first-priority adapters the `deployment-failure: warn` policy applies (see the platform integration pages).

## Camunda 7 specifics

- **Wiring in the BPMN:** implement a service task as *Expression* `${myTaskDefinition}` (or *Delegate expression*) - the expression text names the `@WorkflowTask` method's task definition. External tasks (`camunda:topic`) are not supported yet.
- **Transaction boundaries:** the adapter forces `asyncBefore`/`asyncAfter` onto service-like tasks at parse time - every task runs in its own job transaction, aligning the embedded engine with remote BPMS (several tasks in one transaction is an anti-pattern). The handler runs INSIDE that job transaction: business changes and engine state commit or roll back together.
- **Retries:** a technical exception rolls back the job transaction; the engine's job executor retries the task (3 attempts by default) and finally creates an incident.
- **`@TaskId` tasks require a *Delegate expression*:** a task wired by *Expression* completes when the expression returns and can never stay open (a guiding error explains this at runtime).
- **Expressions read the workflow aggregate:** gateway conditions, timer definitions and multi-instance collections like `${riskAcceptable}` or `${items}` resolve against the aggregate identified by the business key (getter → boolean getter → field).

## Task-scoped adapter configuration

Adapter properties which vary by task (e.g. a job timeout of a remote BPMS) may be configured at four levels, the most specific configured value wins:

```yaml
vanillabp:
  adapters:
    camunda8:
      job-timeout: PT5M                    # adapter level (base)
  workflow-modules:
    loan-approval:
      workflows:
        RiskAssessment:
          tasks:
            scoreApplicant:
              adapters:
                camunda8:
                  job-timeout: PT30S       # task level (most specific)
```

See the adapter's documentation for its available keys.
