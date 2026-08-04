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
| `@TaskEvent` | `TaskEvent.Event` | the event processed (`CREATED` on delivery; `CANCELED` when the open task's activity is canceled - see below) |
| `@MultiInstanceIndex("element")` | `int` | the current index of the multi-instance iteration |
| `@MultiInstanceTotal("element")` | `int` | the total number of iterations |
| `@MultiInstanceElement("element")` | any | the current element (alternatively via `resolverBean`) |

A method declaring a `@TaskId` parameter is an **asynchronous task**: it is *not* completed when the method returns - complete it later via `ProcessService#completeTask(...)` using that ID.

## Completing and canceling asynchronous tasks

Business code completes an open asynchronous task with `processService.completeTask(aggregate, taskId)` or cancels it with `processService.cancelTask(aggregate, taskId, bpmnErrorCode)` (the error code routes the workflow through an error boundary event). Rules:

- **Call within a transaction** (same rule as `startWorkflow`): the aggregate is saved, and on remote BPMS the actual completion runs AFTER your commit (transaction-outbox pattern) - a rollback takes the completion with it, on every BPMS.
- **The BPMS holding the task is located automatically:** VanillaBP probes the prioritized adapters in order - the basis of the [migration feature](BPMS-migration) (an old and a new BPMS may both be configured; the one knowing the task executes the operation). Successful lookups are cached, so repeated operations on the same workflow skip the probing. If a probed BPMS is temporarily unreachable, the call retries shortly and then fails - it never guesses another BPMS.
- **Unknown task:** if no BPMS knows the task ID, a `TaskNotFoundException` explains the likely causes (wrong/outdated ID, workflow terminated).
- **Already completed:** the operation is a no-op logged as a warning - calling `completeTask` twice (e.g. after a retry) is safe.

`@TaskEvent` parameters deliver lifecycle events: every delivery of the task itself is `CREATED`; when the open task's activity is CANCELED by the workflow (interrupting boundary event, process termination), methods subscribing to `CANCELED` (or `ALL`) are invoked once more with that event - methods without a `@TaskEvent` parameter never see cancellations. Whether cancellations can be delivered is BPMS-specific (see below).

## User tasks

`@WorkflowTask` methods may also be wired to BPMN USER tasks - as **optional notification handlers**: the method is invoked when the task is CREATED (e.g. to send an email or feed an own task list) and receives the task's ID via `@TaskId` - the handle for completing or canceling the task later:

```java
@WorkflowTask(taskDefinition = "approveRequest")
public void approveRequestCreated(final Ride ride, @TaskId final String taskId,
        @TaskEvent final TaskEvent.Event event) {
    // CREATED: notify the assignee; CANCELED: clean up the own task list
}
```

- **Task definition by convention:** Camunda 7 - the user task's *form key*; Camunda 8 / Process-Engine-API - the *external form reference* of the form definition.
- **Optional:** a user task without a handler is fine - it is processed through forms/task lists (e.g. the VanillaBP Business Cockpit); the wiring validation does not complain.
- **Never completes on return:** business code completes the task with `processService.completeUserTask(aggregate, taskId)` or cancels it by BPMN error with `cancelUserTask(aggregate, taskId, errorCode)` - same rules as completing asynchronous tasks (transaction required, BPMS located by probing, `TaskNotFoundException`, idempotent no-op if already completed).
- **Do not throw `TaskException` in notification handlers** - there is nothing to complete by BPMN error at creation/cancellation time; use `cancelUserTask` instead.

## Wiring validation at startup

On every start VanillaBP validates both directions: every executable BPMN task has a matching `@WorkflowTask` method (per BPMN process), and every method matches a task of at least one BPMN process of its workflow module (a class may serve several processes via `secondaryBpmnProcesses`). Defects abort the start with a message naming the task, the process, the workflow module and the fix (e.g. the exact annotation to add). For non-first-priority adapters the `deployment-failure: warn` policy applies (see the platform integration pages).

## Camunda 7 specifics

- **Wiring in the BPMN:** implement a service task as *Expression* `${myTaskDefinition}` (or *Delegate expression*) - the expression text names the `@WorkflowTask` method's task definition. External tasks (`camunda:topic`) are not supported yet.
- **Transaction boundaries:** the adapter forces `asyncBefore`/`asyncAfter` onto service-like tasks at parse time - every task runs in its own job transaction, aligning the embedded engine with remote BPMS (several tasks in one transaction is an anti-pattern). The handler runs INSIDE that job transaction: business changes and engine state commit or roll back together.
- **Retries:** a technical exception rolls back the job transaction; the engine's job executor retries the task (3 attempts by default) and finally creates an incident.
- **`@TaskId` tasks require a *Delegate expression*:** a task wired by *Expression* completes when the expression returns and can never stay open (a guiding error explains this at runtime).
- **Expressions read the workflow aggregate:** gateway conditions, timer definitions and multi-instance collections like `${riskAcceptable}` or `${items}` resolve against the aggregate identified by the business key (getter → boolean getter → field).
- **completeTask/cancelTask** signal the parked execution within your transaction (shared-datasource engines): business data and engine state commit or roll back together - a rolled-back `completeTask` leaves the task open. `@TaskEvent` `CANCELED` IS delivered (boundary events, instance termination), within the engine's cancellation transaction.
- **User tasks:** the form key is the task definition; CREATED/CANCELED arrive via the engine's global task listeners (CREATE/DELETE); `completeUserTask` uses `TaskService.complete`, `cancelUserTask` uses `TaskService.handleBpmnError` - all within your transaction.

## Camunda 8 specifics

- **Wiring in the BPMN:** the task definition is the `zeebe:taskDefinition` type of the service task (also send, business-rule and script tasks).
- **Delivery:** polling job workers, one per task definition of the workflow module. Deliveries are *at least once* - write handlers idempotently (see above). The handler's local transaction commits BEFORE the job is completed; a duplicate delivery whose completion answers "not found" is tolerated silently.
- **Retries:** a technical exception rolls back the local transaction and fails the job with decremented retries - Camunda 8 redelivers until retries are exhausted (then an incident is raised).
- **`job-timeout`:** how long a delivered job stays locked for the worker (default `PT5M`); configure it at any of the four levels (see below). Choose it longer than the handler's worst-case runtime - a too-short timeout causes duplicate invocations.
- **`async-task-timeout`:** `@TaskId` tasks stay open after the handler returns. So the open job is not redelivered while waiting, its lock is extended once to this duration (default `P14D`, adapter level: `vanillabp.adapters.<id>.async-task-timeout`). Complete the task within this horizon (or it is redelivered - idempotency applies).
- **Limitation:** workers subscribe by job type; the same task definition with different resolved `job-timeout` values within one module fails the start with a guiding message.
- **completeTask/cancelTask:** phase one verifies the job still exists right before your commit (a non-advancing lock refresh); the completion/BPMN error reaches the cluster after the commit via the outbox. `@TaskEvent` `CANCELED` cannot be delivered for SERVICE tasks (Zeebe does not notify workers about canceled jobs).
- **User tasks:** Camunda-managed user tasks (`zeebe:userTask`) with an EXTERNAL form reference; the adapter adds V1-compatible `creating`/`canceling` task listeners at deployment (byte-identical to V1 - no new process version on upgrade) consumed like normal jobs, so CREATED **and** CANCELED are delivered. `completeUserTask` completes by the user-task key after your commit; **`cancelUserTask` is not supported on Camunda 8.8** (no engine command to cancel a user task by BPMN error - a guiding error explains it; expected with 8.10).

## Process-Engine-API specifics

- **Wiring in the BPMN:** same convention as Camunda 8 - the `zeebe:taskDefinition` type (the Process-Engine-API itself does not define the mapping).
- **Delivery:** one task subscription per task definition. Deliveries may arrive *at least once* depending on the underlying engine - write handlers idempotently. The local transaction commits BEFORE the completion command (all completions are sent with `ExecutionMode.SYNC`).
- **Routing:** the adapter expects the engine to supply the BPMN process ID as task meta entry `bpmnProcessId`; without it, a task definition used by several processes of one module cannot be routed (guiding error).
- **Retries:** a technical exception rolls back the local transaction and fails the task - retry semantics are the underlying engine's.
- **completeTask/cancelTask:** phase one validates via `ExecutionMode.PREFLIGHT_CHECK`, the actual completion (`completeTask`/`completeTaskByError` with `ExecutionMode.SYNC`) runs after your commit via the outbox. `@TaskEvent` `CANCELED` cannot be delivered (the subscription's termination callback carries no aggregate reference - see the adapter's `GAPS.md`).
- **User tasks:** subscribed via the Task Subscription API (`TaskType.USER`, key = external form reference); CREATED notifications only (no CANCELED - same termination-callback gap); `completeUserTask`/`cancelUserTask` run through the User Task Completion API (PREFLIGHT_CHECK in phase one, SYNC after your commit).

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
