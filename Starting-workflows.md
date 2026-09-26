A workflow is started in one of two ways, and they differ in who owns the workflow aggregate.

1. [Your application starts it](#your-application-starts-it)<br>
   The common case: you build the workflow aggregate and hand it over.
1. [The BPMS starts it](#the-bpms-starts-it)<br>
   A timer, signal or conditional start event fires and VanillaBP builds the aggregate, with or without your help.
1. [A workflow started past VanillaBP](#a-workflow-started-past-vanillabp)<br>
   What the business key of your BPMS has to carry, and what happens when it says something else.
1. [When a workflow ends](#when-a-workflow-ends)<br>
   How your application learns that a workflow finished, and what each BPMS can report about it.

## Your application starts it

This is the common case: your code builds the workflow aggregate, fills it with the data the process needs and hands it to the `ProcessService`.

```java
final var ride = new Ride();
ride.setPickup(request.getPickup());
processService.startWorkflow(ride);
```

The aggregate carries the ID that identifies the workflow from then on, and `startWorkflowByMessage` does the same for a process whose start event waits for a message. Everything about this is your decision, including what the aggregate's ID is.

### On a remote BPMS the start finishes after your commit

Where the BPMS runs outside your application, `startWorkflow` cannot ask it inside your transaction: a BPMS which accepted the start and a transaction which then rolled back would leave a workflow without an aggregate. So your transaction writes the aggregate together with a note that this workflow has to be created, the call returns, and the BPMS is asked once that transaction committed. The note lives in the transaction outbox, and a dispatcher works it off.

That second half can fail after your code is done with it, and your application is not told. Usually the BPMS is only briefly away and the next attempt goes through. Where the reason does not go away, the outbox gives up on the note and keeps it for somebody to repair, which leaves a workflow your application believes in and the BPMS never heard of. You find out in two places. The error written at that moment names the workflow module, the BPMN process and the aggregate. And `vanillabp.outbox.blocked` ([the metrics](Observability#the-metrics)) counts it, which is the number to alert on. What the outbox promises, how long it tries and how such a note is opened again is on your platform's page, [Spring Boot](Spring-Boot-integration#what-the-outbox-guarantees) or [Quarkus](Quarkus-integration#what-the-outbox-guarantees).

The process starts with the aggregate as it is when the start reaches the BPMS, not as it was when your code called `startWorkflow`. Normally those are the same milliseconds apart, because no store waits for a note it has just written. Where a note stays behind, an attribute somebody else changed in the meantime is the one the first gateway reads. That is not an accident of the outbox, it is what a sync point is: a process runs in the present, and every later sync point hands over the aggregate as it is then.

## The BPMS starts it

A process may also start without anybody asking: a **timer** start event fires (once or on a cycle), a **signal** start event receives a broadcast, or a **conditional** start event's condition becomes true. Nobody handed VanillaBP an aggregate here, yet the workflow needs one: tasks are routed by the aggregate's ID and BPMN expressions read its attributes.

VanillaBP builds it for you. Without a line of application code it

- creates an instance of the workflow aggregate (the class needs a constructor without arguments),
- assigns its ID,
- copies the process variables the model set into attributes of the same name, and
- saves it before anything else of the process runs.

### Which ID the aggregate gets

The ID is the most stable identity available, in this order:

1. **What the BPMS identifies the start by.** A remote BPMS reports its process instance key, and using it means a repeated notification finds the aggregate instead of building a second one.
2. **The moment the workflow was created**, where no key is reported and a time is meaningful. An embedded engine writes aggregate and instance in one transaction, so a repetition cannot happen and a time can be the identity. It is the creation moment rather than the time the timer was scheduled for: no engine tells a listener the scheduled time, and on an embedded engine the two are written in one transaction, so the difference costs nothing. That is also why VanillaBP calls this value the start instant rather than a trigger time: the scheduled time is what an adapter reports where its BPMS hands it over, and the moment of the notification where it does not.
3. **A generated ID**, for signals and conditions, which have no natural identity: two workflows started by the same broadcast are two workflows.

The value is converted into whatever type your ID attribute has (`String`, `Instant`, `Long`, `UUID` and the usual date types). Where none of them fits - a numeric ID your database generates - VanillaBP assigns nothing and your persistence layer does it while saving, exactly as it does for `@GeneratedValue` IDs.

### Having a say

Annotate a method of your workflow service if the aggregate needs more than that:

```java
@WorkflowStartedByBpms
public Settlement buildAggregate(final BpmsStartTrigger trigger) {
  return new Settlement(trigger.time(), Region.NORTH);
}
```

or enrich the aggregate VanillaBP built:

```java
@WorkflowStartedByBpms(id = "DailySettlementTimer")
public void enrich(final Settlement settlement, @TaskParam("region") final String region) {
  settlement.setRegion(region);
}
```

The method may take the workflow aggregate, a `BpmsStartTrigger` (kind, time, signal name, start event id) and process variables via `@TaskParam`, in any order. Name the start event with `id` when a process has several; without it the method serves every BPMS-initiated start event of its process. It runs in the transaction VanillaBP opened for the start, and throwing means the workflow does not start: the aggregate is rolled back and the BPMS retries.

A method for a process whose model has no such start event fails the boot with a message naming both, which is usually a renamed start event or a method on the wrong workflow service.

### What the BPMS has to support

| BPMS | How it works |
|------|--------------|
| Camunda 7 | An execution listener on the start event builds the aggregate inside the engine's own transaction and stores its ID as the instance's business key. Aggregate and process instance commit together. |
| Camunda 8 | VanillaBP adds an execution listener to the start event; the listener job builds the aggregate and writes its ID (plus the values shared per `@SyncWithBPMS`) into the instance. The listener gates the workflow, so nothing runs before the aggregate exists. |
| Process-Engine-API | Not supported: the API never reports a start the application did not ask for. Deploying such a process fails with a message naming the element - a workflow without an aggregate could never be processed. |

Message start events are not part of this: those are triggered through `startWorkflowByMessage`, which carries your aggregate.

### Serving several versions of a process

`@WorkflowStartedByBpms(version = ...)` picks the method by the version of the deployed process definition the BPMS started the workflow from, exactly like [`@WorkflowTask(version = ...)`](Workflow-tasks#versions-of-a-process) picks the method serving a task: numbers, ranges and version tags, with overlapping specifications reported when the application starts. A workflow the BPMS starts on its own is created from the version the BPMS decided to use, so the same rule applies without an exception. The same is true for `@WorkflowEnded(version = ...)`. Both take the range of their [`@BpmnProcess`](Workflow-tasks#one-class-per-generation-of-the-model) where they name none themselves, so a class bound to one generation of a model does not repeat the range on its start and end methods either.


## A workflow started past VanillaBP

Both ways above end with VanillaBP knowing the workflow aggregate and its ID. A process can also
come into being without either of them: somebody calls the API of your BPMS, a test fixture creates
an instance, an older integration still starts the process the way it always did.

VanillaBP names a workflow by its workflow aggregate and by nothing else. Where that name lives
differs by BPMS, and that decides what can go wrong.

Camunda 7 keeps a business key, and VanillaBP writes the aggregate's ID into it. The key is the
only name the instance carries, so nothing can contradict it. A workflow somebody else started
carries the key that somebody chose, VanillaBP reads it as an aggregate's ID, and there is no
aggregate of that name. The workflow runs until its first task reaches your application, and that
delivery fails saying which ID it could not find.

Camunda 8 carries the ID in a process variable. A cluster before 8.10 has no business key at all,
so again there is only one name. Cluster 8.10 is the first with a business id on an instance, which
means an instance can hold two names from then on.

Where a BPMS hands VanillaBP a business key AND the aggregate's ID, and the two say different
things, VanillaBP refuses to work on that workflow. The first task it is handed fails with a
message naming both values, the workflow module, the BPMN process and the instance in your BPMS.
Your BPMS then does what it does with any failing task: Camunda 7 and Camunda 8 retry the job and
raise an incident once the attempts are used up.

There are two ways out, and the message names both. Start the workflow through the `ProcessService`,
which is the answer wherever the application can reach it. Or, where another system has to start
it, have that system write the workflow aggregate's ID into the business key.

A workflow which carries **no** business key is not affected. An empty key says nothing, so it
cannot contradict anything. The same holds the other way round: a workflow you took over when you
upgraded from VanillaBP 1 on Camunda 7 carries a business key and no process variables at all,
because version 1 let the model read the aggregate directly. There is nothing to compare the key
against, so nothing is refused and your migrated workflows keep running.

## When a workflow ends

The other end of the same story: your application may want to know that a workflow finished, and modelling a service task in front of every end event just to learn it is BPMN noise. Annotate a method instead:

```java
@WorkflowEnded
public void rideFinished(final Ride ride, final WorkflowEnd end) {
  ride.setClosedAt(end.time());
}
```

VanillaBP loads the workflow aggregate, calls the method and saves it. Name an end event with `@WorkflowEnded(id = "Event_Rejected")` where a process ends in several places and you care which one it was; without an id the method serves every end.

Nothing about it is mandatory, and **a model pays nothing where no method exists**: every adapter attaches its listener only for processes whose workflow service declares one.

### What you can rely on

- **At-least-once.** A redelivered notification calls the method again, so make it idempotent - recording a status is.
- **The transaction depends on the BPMS.** An embedded engine ends the workflow and calls your method in ONE transaction, so a failure rolls both back. A remote BPMS delivers the notification afterwards; a failure there means the BPMS retries the delivery, not the workflow.
- **An aggregate you already deleted is not an error.** VanillaBP logs it and skips the notification.

### What each BPMS reports

| BPMS | Kind | End event |
|------|------|-----------|
| Camunda 7 | `COMPLETED` and `CANCELED` - the engine's delete reason tells an instance somebody ended from one which ran to its end | the element the instance ended at, which is the end event for a regular end |
| Camunda 8 | `COMPLETED`, and `CANCELED` from the 8.10 release line on - before that line the cluster runs end listeners of completed instances only, and a cancelled instance is removed without them | not reported: the listener sits on the process, not on the end event |
| Process-Engine-API | not supported - the API delivers tasks and reports nothing about an instance which ended. A `@WorkflowEnded` method for a process running there yields a WARN naming it; the workflow itself runs normally |

The table is the honest state, not a promise: an adapter reports the kinds its BPMS can tell apart and nothing more.

How a model looks decides nothing here. A terminate end event and an interrupting event subprocess read like a cancelation, and both Camunda engines report them as `COMPLETED`. Which modelled paths a BPMS calls a cancelation is its own business, so ask its adapter's documentation rather than the model.

### This cancel is not BPMN's cancel event

`WorkflowEnd.Kind.CANCELED` says one thing only: the workflow ended without reaching an end event. BPMN uses the
same word for something else entirely, a cancel event, and that one belongs to a transaction subprocess and may
not be modelled anywhere else. The two have nothing to do with each other, and no adapter of VanillaBP serves,
rewrites or refuses a transaction subprocess, which each adapter's *Deviations* page says. The same shift of
meaning is in [`cancelTask`](Workflow-tasks#completing-and-canceling-asynchronous-tasks), which sends a BPMN
error rather than a cancel event.
