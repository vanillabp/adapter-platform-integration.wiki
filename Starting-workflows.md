A workflow is started in one of two ways. Either your application starts it, or it reaches your application already running. Both end with a workflow aggregate your code built, and that aggregate is what names the workflow.

1. [Your application starts it](#your-application-starts-it)<br>
   The common case: you build the workflow aggregate and hand it over.
1. [A workflow nobody started through VanillaBP](#a-workflow-nobody-started-through-vanillabp)<br>
   A timer fires, a signal arrives, or somebody uses the BPMS directly. Your code builds the workflow aggregate.
1. [How VanillaBP tells the two apart](#how-vanillabp-tells-the-two-apart)<br>
   The name the BPMS holds, where each BPMS keeps it, and what happens when it holds a name VanillaBP did not give.
1. [When a workflow ends](#when-a-workflow-ends)<br>
   How your application learns that a workflow finished, why a called process does not count, and what each BPMS can report about it.

## Your application starts it

This is the common case: your code builds the workflow aggregate, fills it with the data the process needs and hands it to the `ProcessService`.

```java
final var ride = new Ride();
ride.setPickup(request.getPickup());
bpms.startWorkflow(ride);
```

The aggregate carries the ID that identifies the workflow from then on, and `startWorkflowByMessage` does the same for a process whose start event waits for a message. Everything about this is your decision, including what the aggregate's ID is. VanillaBP passes that ID to the BPMS, which holds on to it: [how VanillaBP tells the two apart](#how-vanillabp-tells-the-two-apart) says where.

### On a remote BPMS the start finishes after your commit

Where the BPMS runs outside your application, `startWorkflow` cannot ask it inside your transaction: a BPMS which accepted the start and a transaction which then rolled back would leave a workflow without an aggregate. So your transaction writes the aggregate together with a note that this workflow has to be created, the call returns, and the BPMS is asked once that transaction committed. The note lives in the transaction outbox, and a dispatcher works it off.

That second half can fail after your code is done with it, and your application is not told. Usually the BPMS is only briefly away and the next attempt goes through. Where the reason does not go away, the outbox gives up on the note and keeps it for somebody to repair, which leaves a workflow your application believes in and the BPMS never heard of. You find out in two places. The error written at that moment names the workflow module, the BPMN process and the aggregate. And `vanillabp.outbox.blocked` ([the metrics](Observability#the-metrics)) counts it, which is the number to alert on. What the outbox promises, how long it tries and how such a note is opened again is on your platform's page, [Spring Boot](Spring-Boot-integration#what-the-outbox-guarantees) or [Quarkus](Quarkus-integration#what-the-outbox-guarantees).

The process starts with the aggregate as it is when the start reaches the BPMS, not as it was when your code called `startWorkflow`. Normally those are the same milliseconds apart, because no store waits for a note it has just written. Where a note stays behind, an attribute somebody else changed in the meantime is the one the first gateway reads. That is not an accident of the outbox, it is what a sync point is: a process runs in the present, and every later sync point hands over the aggregate as it is then.

## A workflow nobody started through VanillaBP

A process may also start without your application asking for it. A **timer** start event fires, once or on a cycle. A **signal** start event receives a broadcast. A **conditional** start event's condition becomes true. And anybody with access to your BPMS can start any process directly: an operator, a test fixture, an older integration which still starts the process the way it always did.

Such a workflow has no workflow aggregate, and it needs one: tasks are routed by the aggregate's ID and BPMN expressions read its attributes. VanillaBP builds none of its own. An object which comes into existence without your code carries none of your values, and here that would be the first thing that ever happens to the workflow. Your workflow service builds it:

```java
@WorkflowStartedByBpms
public Settlement buildAggregate(final BpmsStartTrigger trigger, @TaskParam("region") final String region) {
  return new Settlement(UUID.randomUUID().toString(), region);
}
```

The aggregate the method returns names the workflow. The ID of a workflow is the ID of its workflow aggregate, and you assign it: in the method, or by leaving it empty and letting your persistence layer assign one while saving, the way it does for a `@GeneratedValue` ID. An aggregate whose ID is still empty after saving ends the start with a message saying so, because there would be nothing to call the workflow by.

The method may take a `BpmsStartTrigger` and process variables via `@TaskParam`, in any order, which is the binding a `@WorkflowTask` method has. The workflow aggregate is not among them, since it does not exist before this method runs. The method runs in the transaction VanillaBP opened for the start, and the aggregate is saved afterwards. Throwing means the workflow does not start: the aggregate is rolled back and your BPMS does with the failure what it does with any failing handler.

Calling `aggregateChanged` inside the method for the aggregate it builds does nothing, so code which reports every change it makes may run here unchanged. Nobody can find the workflow while the method runs, and the values the aggregate shares reach the BPMS anyway when the start is done. An aggregate counts as being built while it has no ID yet or an ID your persistence does not know. Where the method returns an aggregate which exists already, a call for it works as it does everywhere else.

Name the start event where a process has several of them and the aggregate differs per event:

```java
@WorkflowStartedByBpms(id = "DailySettlementTimer")
public Settlement buildScheduledSettlement(@TaskParam("region") final String region) {
  return new Settlement(UUID.randomUUID().toString(), region);
}
```

Without an `id` the method serves every start event of its process. A method naming a start event the model does not have fails the boot with a message naming both, which is usually a renamed start event or a method on the wrong workflow service.

### The trigger says what fired, not when

`BpmsStartTrigger` carries the kind of the start event (`NONE`, `MESSAGE`, `TIMER`, `SIGNAL` or `CONDITIONAL`), the name of the signal where it was one, and the BPMN ID of the start event.

There is no time in it. No BPMS tells a start listener the time it scheduled the start for, so an adapter would have to invent that value.

When a start event fired is therefore a value of your own. Model it as a process variable, fill it by an expression in the BPMN model, and read it as a `@TaskParam` of a TASK behind the start event. Not of the method which builds the aggregate: on Camunda 8 that method runs on a listener job of the start event itself, and such a job sees only the variables the instance was created with. A timer start creates none, so the value would not be there yet.

A moment written by an expression is not the same text on both engines. Camunda 7 writes `2026-09-26T08:08:29.728Z` and Camunda 8 writes `2026-09-26T08:12:21.785@GMT`, because FEEL prints the zone region instead of the offset and the broker's zone decides which one. Keep the value as a `String` where the same workflow module has to run on both, or parse it where you read it.

### When the method is required

A process whose BPMS fires a start event by itself, a timer, a signal or a condition, needs the method. An application without one does not boot, and the message names the process, the start event and the method to write. You learn it while the models are deployed, not when the timer fires at three in the morning. The check is made per start event, so a process with a timer start and a signal start cannot serve one of them and fire the other into nothing.

A plain or a message start event is not judged that way. That is the shape your own start has, and demanding a method for it would refuse every ordinary process. Where somebody starts such a process past VanillaBP all the same, that one start is refused, and the message carries the method to write.

A start event of an event subprocess never reaches the method. It fires inside a workflow which is already running, and that workflow has its aggregate already (see [event subprocesses](Event-subprocesses)).

### What the BPMS has to support

| BPMS | How it works |
|------|--------------|
| Camunda 7 | An execution listener on the start event runs inside the engine's own transaction, so the workflow aggregate and the process instance commit together. The instance's business key holds the aggregate's ID. |
| Camunda 8 | The adapter injects an execution listener into the start event. Its job gates the workflow, so nothing runs before the aggregate exists, and the job is completed with the aggregate's ID and the values shared per `@SyncWithBPMS` as process variables. |
| Process-Engine-API | Not supported: the API never reports a start the application did not ask for. Deploying a process with a timer, signal or conditional start event fails with a message naming the element, because a workflow without an aggregate could never be processed. |

### Serving several versions of a process

`@WorkflowStartedByBpms(version = ...)` picks the method by the version of the deployed process definition the BPMS started the workflow from, exactly like [`@WorkflowTask(version = ...)`](Workflow-tasks#versions-of-a-process) picks the method serving a task: numbers, ranges and version tags, with overlapping specifications reported when the application starts. A workflow the BPMS starts on its own is created from the version the BPMS decided to use, so the same rule applies without an exception. The same is true for `@WorkflowEnded(version = ...)`. Both take the range of their [`@BpmnProcess`](Workflow-tasks#one-class-per-generation-of-the-model) where they name none themselves, so a class bound to one generation of a model does not repeat the range on its start and end methods either.

## How VanillaBP tells the two apart

The kind of the start event decides nothing here. Anybody with access to the engine can start any process, and a timer start event says nothing about who started this one instance. What decides is the state of the workflow: does the BPMS already hold a name for it?

Where that name is kept differs per BPMS. Camunda 7 keeps it as the business key. Camunda 8 and the Process-Engine-API have no business key VanillaBP uses, so the name lives in a process variable named after your aggregate's ID attribute. That is the same variable every other part of VanillaBP reads a workflow by on those BPMS. VanillaBP asks for the business key first and reads the variable where there is none, so one rule serves every BPMS.

There are three answers.

- The BPMS holds a name and a workflow aggregate carries it: the workflow is already yours and nothing is built. That is your own start, and it is also what makes a repeated notification harmless, because the second delivery finds the same aggregate.
- The BPMS holds no name: nobody started this workflow through VanillaBP. Your `@WorkflowStartedByBpms` method builds the aggregate, and the name it chose is written into the BPMS.
- The BPMS holds a name no workflow aggregate carries: the start is refused, which the next section is about.

A name the BPMS holds which cannot even be an ID of your aggregate, a text against a numeric ID, is a name no aggregate carries and takes the same refusal. There is no separate case for it, because there is no separate outcome.

### A name VanillaBP did not give

VanillaBP names a workflow and nobody else does. A workflow somebody started with a business key of their own, or with the ID variable already filled, carries a name no workflow aggregate of yours has, and VanillaBP refuses to work on it. The message names that value, where the BPMS keeps it, the workflow module, the BPMN process and the instance in your BPMS. Refusing is all VanillaBP does. What follows is what your BPMS does with any failing handler: Camunda 7 and Camunda 8 retry and raise an incident once the attempts are used up.

There are two ways out, and the message names both. Start the workflow through the `ProcessService`, which is the answer wherever your application can reach it. Or start it without a name of your own and let the `@WorkflowStartedByBpms` method name it.

Where the BPMS does not report such a start at all, your application notices it at the first task of that workflow. That delivery fails, naming the ID it looked for and the aggregate class it found nothing under.

One thing stays invisible, and no BPMS can change it. A name somebody chose which happens to be the ID of an aggregate you already have attaches that workflow to that aggregate without a word. There is one value, it names an aggregate which exists, and that is exactly what your own start looks like.

A workflow you took over when you upgraded from VanillaBP 1 on Camunda 7 is not affected. It carries its aggregate's ID in the business key and nowhere else, which is the name VanillaBP reads, and the aggregate is there. Nothing is refused, and your migrated workflows keep running.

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

### A called process is part of the workflow

A process you declare in `secondaryBpmnProcesses` and which a call activity starts runs on the workflow aggregate of the process which called it. It is a step of that workflow, not a workflow of its own. So its end does not call your `@WorkflowEnded` method, and neither does its cancelation by a boundary event on the call activity. Your method runs once, when the workflow at the top ends. The same holds for the start: the start of a called process builds no aggregate and never calls a `@WorkflowStartedByBpms` method. A called process with a timer, signal or conditional start event stops the start of your application, because nothing would build the aggregate of an instance such an event creates.

The tasks of a called process still behave as before: they belong to the called process (see [Workflow tasks](Workflow-tasks)), and an open task the end of a called instance took away is still reported as canceled.

A process is either a workflow of its own or a step of one workflow, never both. So classes of two workflow aggregates must not declare the same process, and the start stops if they do. [Workflow tasks](Workflow-tasks#a-process-belongs-to-one-workflow-aggregate) says how to decide, and what a call activity of a workflow of its own means.

One kind of secondary process keeps its own start and end: the id a renamed process left behind, with no model in your application any more. The workflows your BPMS still runs under that id were started under it, so for them that id is the process at the top.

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
