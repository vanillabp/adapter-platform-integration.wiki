An extension takes part in deploying your workflow modules next to the [adapter](BPMS-adapters) of your
BPMS. The [Business Cockpit](https://github.com/vanillabp/business-cockpit) is one: you add its
dependency, configure it, and then write methods in your workflow service which carry annotations of
that extension, the way you write `@WorkflowTask` methods for the tasks of your model. This page is
about what happens to those methods, since that part is VanillaBP's and is the same for every
extension you will ever add.

1. [Methods of yours which belong to an extension](#methods-of-yours-which-belong-to-an-extension)<br>
   Where they live and what an extension does with them.
1. [Which of your methods an event reaches](#which-of-your-methods-an-event-reaches)<br>
   The rule when two of your methods could serve the same element, and the identity VanillaBP is
   moving to.
1. [Methods for one version of your model](#methods-for-one-version-of-your-model)<br>
   How to keep a method for an older model next to the one for the model you deploy today.
1. [What the start says about them](#what-the-start-says-about-them)<br>
   The line to read when a method of yours is never called.
1. [What an extension may do to your workflow aggregate](#what-an-extension-may-do-to-your-workflow-aggregate)<br>
   The one thing worth knowing before you let a handler write.
1. [If you are building an extension: which BPMS holds this workflow](#if-you-are-building-an-extension-which-bpms-holds-this-workflow)<br>
   The question to ask before you talk to a BPMS, and what the answer carries.
1. [If you are building an extension: which process variables your methods read](#if-you-are-building-an-extension-which-process-variables-your-methods-read)<br>
   The names to ask a BPMS for which hands out only the variables you name.
1. [If you are building an extension: what runs when](#if-you-are-building-an-extension-what-runs-when)<br>
   The order VanillaBP promises, the order it deliberately does not, and where the BPMS half is
   written down.
1. [If you are building an extension: work for after the commit](#if-you-are-building-an-extension-work-for-after-the-commit)<br>
   The outbox of VanillaBP is yours too, it carries a payload if you need one, and the
   youngest call may replace the one still waiting.

## Methods of yours which belong to an extension

An extension brings an annotation of its own and you put it on a public method of a
`@WorkflowService` class. The Business Cockpit's details providers are such methods. VanillaBP finds
them while your application starts, and when the extension's event happens it loads the workflow
aggregate, binds the parameters, calls your method and saves the aggregate, all in one transaction.
Those are the steps a `@WorkflowTask` method goes through, which is why the two kinds of methods can
stand next to each other in one class.

Such a method may read a process variable with `@TaskParam`, where the extension allows it. The
extension can ask VanillaBP which variables your methods read, so it fetches those and no others.

A method is found only if it is public and only if it carries the annotation itself. An override
which repeated no annotation is not found, and neither is a protected one. Both are named while your
application starts, because an extension behaves as if you had never written such a method and
nothing else would ever tell you.

## Which of your methods an event reaches

An extension names the element its event is about, and it usually has more than one name for it: the
`id` the modeller gave the element, and the task definition your BPMN carries for it. Your methods
name one of them, so two methods of yours can both be candidates for one event.

The extension offers those names in an order and the first one a method of yours serves wins. The
order is the extension's, and VanillaBP asks every extension for the same one: **the BPMN element id
first, the task definition after it.** So where you have written both, the method naming the element
id is the one which runs.

That order is a direction rather than a taste. The element id is the identity VanillaBP is moving
everything to, the `taskDefinition` attribute will disappear from the annotations, and a VanillaBP
BPMN of our own names element ids only, with the adapter adding what its BPMS needs. A method naming
the element id therefore keeps working unchanged when that happens, and one naming the task
definition is the one you will have to touch.

A method which serves every element of a BPMN process is the fallback. It runs where none of the
offered names is served by anybody, so it may stand next to methods for single elements and the
specific one always wins. Two methods of yours naming the same element end the start of your
application: which of them was meant cannot be guessed. The next section is the one case where two
of them may stand there.

An element of a called process belongs to that called process, not to the process at the top which
your aggregate was started with. You declare the called process in `secondaryBpmnProcesses` of your
workflow service, and your methods for its elements are found under its id. An extension passes that
id with every question and every call, which is the id the BPMS reports for the element. The id of
the process at the top may find the same method, because your class serves every process it
declares. But the version the event names belongs to the called process, and under the wrong id it
is compared with the versions of the wrong process. The process at the top counts in one place only:
it names the workflow your aggregate is, see [Where a workflow is](#where-a-workflow-is).

## Methods for one version of your model

An extension may let you name the versions of the BPMN process a method is for, the way
[`@WorkflowTask(version = ...)`](Workflow-tasks#versions-of-a-process) lets you. You write the same
specifications there, a version tag as well as a number:

```java
@UserTaskDetailsProvider(element = "Activity_Review", version = "<10")
public void detailsOfTheOldReview(...)

@UserTaskDetailsProvider(element = "Activity_Review", version = ">=10")
public void detailsOfTheNewReview(...)
```

Both methods serve the same element and both may stand there, because the versions they name do not
overlap. Overlapping ones end the start of your application and the message names both, since which
of them was meant cannot be guessed. A method naming no version serves every version, so an
application which knows one generation of its model writes nothing and nothing changes for it.

Two things are worth knowing before you write a version there. The version the extension reports is
the one your BPMS counts, so what you write is compared to that and not to a version you display
somewhere. And an extension can only choose by a version it has: a Camunda 8 job carries the version
of its process, a Camunda 7 process definition knows it, and an engine behind the Process-Engine-API
reports a version tag only where it fills one. Where an extension reports no version, a method naming
one can never run, and your start says so for each of them, naming the method and the extension. Then
either the version goes off your method or the extension is the one to ask.

Unlike a `@WorkflowTask` method, a method of an extension does not take the version of the
`@BpmnProcess` of its class. It serves every version until it names one itself.

## What the start says about them

For every extension, workflow module and BPMN process, your log carries one line naming the methods
which were wired and the keys each of them serves:

```
Extension 'business-cockpit' serves BPMN process 'LoanApproval' of workflow module 'loan' with these
@UserTaskDetailsProvider methods: 'com.acme.LoanService#reviewDetails' serves 'Activity_Review';
'com.acme.LoanService#everyTask' serves every element of the BPMN process. Of the keys an invocation
offers, the first one a method serves wins; a method serving every element runs where none of them is
served.
```

Read it when a method you have written is never called. Either it is not in the line, and then it was
not found, or it is in the line under a key the extension never offers.

## What an extension may do to your workflow aggregate

A handler an extension calls gets your workflow aggregate and may change it, and VanillaBP saves it
afterwards. That makes the extension a second writer on an aggregate your own code writes too, and
where your aggregate has no version attribute a lost write goes unnoticed. Your application start
warns about it once per BPMN process, and
[Two writers on one aggregate](Workflow-aggregates#two-writers-on-one-aggregate) is the page which
shows the ways out.

An extension whose handlers never write can say so, and then there is no warning and nothing is
saved. So a warning you do read is about an extension which may really write.

## If you are building an extension: which BPMS holds this workflow

Ask before you talk to a BPMS about a running workflow. During a
[migration](BPMS-migration) the answer changes per workflow, so addressing the first-priority
adapter would be wrong for every workflow which has already moved. Both platforms give you a
`WorkflowElection` bean, and it runs the same election every operation of VanillaBP runs.

`adapterIdOfWorkflow` answers which adapter holds the workflow. `locationOfWorkflow` answers the
same plus the BPMS' own id of that workflow, because both stand in the same row: VanillaBP writes
a record for every task delivery and keeps the workflow id next to the adapter id. `null` as the
workflow id means nobody knew one, which is a regular answer.

Write that id into your own records, print it beside ours, and hand it back to VanillaBP later.
Do not send commands to the engine with it: the shape of that id belongs to the adapter, and an
extension talking to a cluster behind the adapter's back is outside everything VanillaBP
promises. And do not read a non-null id as "this workflow is still running" - the record is
history, the election is the answer about now.

What to know before you call either of them is the waiting. Where a hint says an adapter holds
the workflow and that adapter's read model has not caught up, the election waits that adapter's
window out, because nobody repeats the question for an extension. On a Camunda 8 cluster that
window is ten seconds, and an extension which asks this from inside a transaction of the
application holds that transaction, its database connection and its locks for as long as the
wait lasts.

Most of the time nothing is waited for. Both methods first read the row VanillaBP writes when a
workflow starts. That row names the adapter which started the workflow, and a workflow does not
change its BPMS, so where that adapter is still configured for the workflow, it and the workflow id
of the row are the answer. No BPMS is asked. For the same reason the two methods do not throw after
the workflow ended, for as long as the row lives (`vanillabp.delivery.workflow-start-retention`).
The waiting above is left for a workflow without such a row: one started before you upgraded, one
whose row passed its period, or one whose adapter reports no workflow id.

### Where a workflow is

`workflowIdOf` answers the id of the workflow and nothing else, and it elects nothing: no BPMS is
asked, nothing is waited for, and nothing is thrown. Ask it where you want the id for a report of
your own rather than because you are about to talk to an engine - which is the case the paragraph
above is for, and the only one which has to pay the waiting.

It reads what VanillaBP persisted: the row written when the workflow started, and the rows of that
workflow's task deliveries. So it answers from the moment the workflow came into existence, which is
the window in which a BPMS answering from a read model reports nothing at all. The id is the one of
the workflow your AGGREGATE is, which on a BPMS with call activities is the outermost instance.

An empty answer covers several situations and tells none of them apart: this application never
started that workflow, the start happened before you upgraded, your adapter names no id, the period
`vanillabp.delivery.workflow-start-retention` passed, there is no store for that aggregate, or the
BPMN process is not part of this application. Empty therefore means "VanillaBP does not know" and
never "there is no such workflow". Everything the paragraph above says about what you may do with
the id holds here as well.

`workflowStartOf` reads the same rows and answers the id together with the version of the process
the workflow runs on, and with the adapter which started the workflow. A workflow does not change
its BPMS, so that adapter holds it until its end, and you learn it here without an election. Ask it
where you show details per version. It is empty exactly where
`workflowIdOf` is empty. An empty version inside an answer means one of two things, and
`versionsAreReported` tells you which. Where it is `true`, the adapter of that workflow reports
versions and the version may still come: a later report of the same start brings it, and so does a
task of that workflow which waits for your application. Where it is `false`, the BPMS has no
versions, and waiting means waiting forever.

### The open user tasks of a workflow

`openUserTasksOf` answers the user tasks of the workflow which VanillaBP handed to your application
and which nobody completed or cancelled yet. Like `workflowIdOf` it elects nothing. It reads the
rows of the task deliveries, so it answers right after a task was delivered and may be asked inside
a transaction of your application.

Each task names two ids. `workflowId` is the workflow your aggregate is, taken from the row written
when the workflow started. `subWorkflowId` is the instance the task runs in. For a task of the main
process both are the same. For a task of a called process the second one is the instance the call
activity created, and `bpmnProcessId` and `processVersion` belong to that called process. Without a
start row, `workflowId` is empty and `subWorkflowId` is still there.

An empty list means "VanillaBP knows of no open user task", not "there is none". It is empty for a
task delivered before you upgraded, for a store which cannot be read and for a BPMN process this
application does not serve. Look for a task the list does not have in another way.

## If you are building an extension: which process variables your methods read

Some BPMS hand out only the variables a subscriber named. A Camunda 8 job worker is one, and so is a
subscription through the Process-Engine-API. If your contract allows `@TaskParam`
(`CoreHandlerParameter.TASK_PARAM`), you have to name those variables before the first event arrives.
Ask `ExtensionHandlers` for them:

```java
final var names = extensionHandlers.taskParameterNames(
    UserTaskDetailsProvider.class,
    workflowModuleId,
    bpmnProcessId,
    List.of(elementId, taskDefinition));
```

Pass the keys in the order you pass them to `HandlerCall`. VanillaBP walks them the way it walks them
for an invocation, but for every version of the BPMN process at once. A method naming the first key
for every version ends the walk. Otherwise the later keys count too, and in the end the method serving
every element. The answer is the union of what those methods read, because the event has to carry
what any of them reads. Where several methods split the versions of one key between them, the method
serving every element counts although it may never run. So you may fetch one variable too many, but
you never miss one.

The answer is per workflow module and BPMN process, like the one VanillaBP's own adapters get for
`@WorkflowTask` methods. It names exactly the `@TaskParam` parameters VanillaBP binds, sorted and
each once. A parameter one of your own binders claims is not among them. Multi-instance values are not
among them either.

## If you are building an extension: what runs when

An extension deploys alongside the adapter of the BPMS, and both of them work on the same BPMN model.
So there is one order to know, and VanillaBP promises it:

**The adapter runs before every extension.** It has wired a BPMN process before any extension sees
that process, and it is processing workflows before any extension is started. Shutdown is the mirror
image: extensions are stopped first and the adapters last, so nothing is stopped while something else
still feeds it.

Build on that instead of on a position. Add what you need relative to what the adapter already put
there: on Camunda 8 the Business Cockpit adds its `creating` listener behind the last `creating` one
and its other listeners behind everything, VanillaBP's `canceling` included; on Camunda 7 there is
`Camunda7EngineCustomizer.parseListenersAfter`, with `parseListenersBefore` for the rare case of
having to see an element before the adapter touched it. The Process-Engine-API has no listeners and
nothing to order. An extension which has to run before the adapter says so and gets an entry point of
its own; do not try to arrange it with a number.

**The order of two extensions among themselves is not promised.** They are sorted by the order each
of them asks for, and two extensions which do not know each other cannot agree on a number, so two
asking for the same one run in the order the platform happened to collect their beans in, and nothing
promises that this order stays. This is why VanillaBP has no first and last position for anybody to
claim: a relative hook needs no agreement between two extensions, and a number does.

If two extensions have a handler for the same event and both let the aggregate be saved, the order
is not the only thing you do not get. That pair is in
[Two writers on one aggregate](Workflow-aggregates#two-extensions-against-each-other).

**Whatever you do to the BPMS goes through the adapter's own API.** Everything above is VanillaBP's
and is the same on every BPMS. The rest is not, and the adapter of each BPMS has a page for it, so
read that page before you talk to an engine yourself. On Camunda 8 that is
[Extending the adapter](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Extending-the-adapter),
and the part which costs the most when it is missed is opening a job worker: a worker of yours goes
through three calls of the adapter, one for the counters an operator reads, one for the lease the
application configured, and one which counts your worker among the connections that client holds.
Skip the last and the adapter's startup check misses exactly the connections which take your
application over the limit.

## If you are building an extension: work for after the commit

Something your extension has to send somewhere else does not belong in the transaction your
handler runs in. The remote call may succeed while the transaction rolls back, and then you have
reported something which never happened. VanillaBP has a transaction outbox for exactly that, and
an extension uses the same one the platform uses for its own two-phase calls. Phase one is the
transaction your handler runs in and phase two is the moment after its commit, so the names say
when work runs and not who runs it: a call to a BPMS is one kind of phase-two work and your own
operation is another.

You register an operation of your own, with a name carrying your namespace
(`my-extension:NOTIFY`), and you get its calls back in a handler of yours after the transaction
committed. The store writes the entry in the caller's transaction, so the entry exists if and only
if the work it belongs to was committed, and it retries your handler until it succeeds.

A call carries identifiers: the workflow module, the BPMN process, the workflow aggregate and the
arguments you put on it. Where you need the state your extension saw at the moment it planned the
call - because the receiver wants that state and not the one an hour later - pass it as a payload:

```java
PhaseTwoCall.of(MY_OPERATION, workflowModuleId, bpmnProcessId, aggregateId, null, args, bytes);
```

The bytes are yours. VanillaBP stores them, hands them back to your handler unchanged and reads
nothing in them, so the format is a matter between you and whoever receives them. A payload is at
most one mebibyte, the same limit on every store, so an application does not discover a narrower
one by moving from one database to another.

The bytes do not travel in the outbox entry itself. They lie in a store of their own next to it,
written in the same transaction, and the entry names them. What that costs is one read per dispatch
attempt of a call which carries a payload, and nothing for a call which carries none: such a call
writes no row either, and an application whose extensions never pass one keeps a payload store
which stays empty. The bytes are removed when the entry was dispatched.

### A younger call takes the place of one still waiting

Two calls of one operation and one workflow collide while the first one waits for its dispatch,
and the outbox collapses them into one. Which of the two survives is yours to choose.

By default the one planned first survives, and the second `schedule` answers `false`. That is
right for a call which only names an operation, because the dispatch reads whatever it needs
when it runs.

It is wrong for a call carrying a payload, because a payload is a state and the older entry
holds the older state. Say so, and the youngest call takes the waiting entry's place instead:

```java
outbox.scheduleReplacingWhatIsStillWaiting(
    PhaseTwoCall.of(MY_OPERATION, workflowModuleId, bpmnProcessId, aggregateId, null, args, bytes)
        .replacingWhatIsStillWaiting());
```

The waiting entry keeps its key and gets your younger call, payload and all, in the transaction
you plan it in. The bytes of the call it replaced go with it, so the store holds one payload per
waiting entry however often you report. If your receiver stands for ten minutes, the user gets
one message per workflow afterwards and not ten.

One entry is not replaced: the one a dispatch has already taken for itself. That one runs to its
end and your younger call becomes an entry of its own, so your handler is called twice and the
second call carries the younger state. There is no way around it, because the dispatch may have
reached your receiver already, and taking the work away from it would be a report nobody sent.
Where two reports of one state are one too many for your receiver, keep the younger by its
timestamp.

The operations VanillaBP owns cannot ask for this. They write to the BPMS and read what they
need when they run, so a younger call has nothing to bring along for them. Trying it on one of
them is refused where you try it, with a message saying why.

An outbox store of your own has to learn this. Implement
`PhaseTwoOutbox.scheduleReplacingWhatIsStillWaiting`, and never replace an entry a dispatch has
taken. A store which does not implement it keeps the older state and writes a warning naming
itself, so you find out from the log rather than from a report which is quietly out of date.
