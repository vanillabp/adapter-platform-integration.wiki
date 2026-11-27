An extension takes part in deploying your workflow modules, next to the [adapter](BPMS-adapters) of
your BPMS (business process management system). The
[Business Cockpit](https://github.com/vanillabp/business-cockpit) is one. You add its dependency and
configure it. Then you write methods in your workflow service which carry annotations of that
extension, the same way you write `@WorkflowTask` methods for the tasks of your model. This page is
about what happens to those methods. That part belongs to VanillaBP, and it is the same for every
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
   The one thing to know before you let a handler write.
1. [If you are building an extension: which BPMS holds this workflow](#if-you-are-building-an-extension-which-bpms-holds-this-workflow)<br>
   The question to ask before you talk to a BPMS, and what the answer carries.
1. [If you are building an extension: which process variables your methods read](#if-you-are-building-an-extension-which-process-variables-your-methods-read)<br>
   The names to ask for, when a BPMS hands out only the variables you name.
1. [If you are building an extension: what runs when](#if-you-are-building-an-extension-what-runs-when)<br>
   The order VanillaBP promises, the order it does not promise on purpose, and where the BPMS part
   is written down.
1. [If you are building an extension: work for after the commit](#if-you-are-building-an-extension-work-for-after-the-commit)<br>
   You can use the outbox of VanillaBP too. It carries a payload if you need one, and the
   youngest call may replace the one still waiting.
1. [If you are building an extension: a workflow found suspended](#if-you-are-building-an-extension-a-workflow-found-suspended)<br>
   The one call you get while workflows run, and the three things you may do in it.

## Methods of yours which belong to an extension

An extension brings its own annotation. You put it on a public method of a `@WorkflowService` class.
The details providers of the Business Cockpit are such methods. VanillaBP finds them while your
application starts. When the event of the extension happens, VanillaBP loads the workflow aggregate,
binds the parameters, calls your method and saves the aggregate, all in one transaction. A
`@WorkflowTask` method goes through the same steps. That is why the two kinds of methods can stand
next to each other in one class.

Such a method may read a process variable with `@TaskParam`, if the extension allows it. The extension
can ask VanillaBP which variables your methods read. So it fetches those and no others.

A method is found only if it is public and only if it carries the annotation itself. An override which
does not repeat the annotation is not found. Neither is a protected method. The start names both,
because the extension behaves as if you had never written such a method, and nothing else would ever
tell you.

## Which of your methods an event reaches

An extension names the element its event is about. It usually has more than one name for it: the `id`
the modeller gave the element, and the task definition your BPMN carries for it. Each of your methods
names one of them. So two of your methods can both be candidates for one event.

The extension offers those names in an order, and the first name which one of your methods serves wins.
The extension sets the order, and VanillaBP asks every extension for the same one: **the BPMN element
id first, the task definition after it.** So if you have written both, the method which names the
element id runs.

This order is a direction, not a matter of taste. VanillaBP is moving everything to the element id as
the identity. The `taskDefinition` attribute will disappear from the annotations. A VanillaBP BPMN of
our own will name element ids only, and the adapter will add what its BPMS needs. So a method which
names the element id keeps working unchanged when that happens. A method which names the task
definition is the one you will have to change.

A method which serves every element of a BPMN process is the fallback. It runs where nobody serves any
of the offered names. So it may stand next to methods for single elements, and the specific method
always wins. If two of your methods name the same element, your application does not start, because
nobody can guess which of them you meant. The next section is the one case where two of them may stand
there.

An element of a called process belongs to that called process. It does not belong to the process at
the top, which your aggregate was started with. You declare the called process in
`secondaryBpmnProcesses` of your workflow service. Your methods for its elements are found under its
id. An extension passes that id with every question and every call. It is the id the BPMS reports for
the element. The id of the process at the top may find the same method, because your class serves
every process it declares. But the version the event names belongs to the called process. Under the
wrong id, it is compared with the versions of the wrong process. The process at the top counts in one
place only: it names the workflow your aggregate is, see [Where a workflow is](#where-a-workflow-is).

## Methods for one version of your model

An extension may let you name the versions of the BPMN process a method is for, the same way as
[`@WorkflowTask(version = ...)`](Workflow-tasks#versions-of-a-process). You write the same
specifications there, a version tag as well as a number:

```java
@UserTaskDetailsProvider(element = "Activity_Review", version = "<10")
public void detailsOfTheOldReview(...)

@UserTaskDetailsProvider(element = "Activity_Review", version = ">=10")
public void detailsOfTheNewReview(...)
```

Both methods serve the same element. Both may stand there, because the versions they name do not
overlap. If they overlap, your application does not start, and the message names both methods, because
nobody can guess which of them you meant. A method which names no version serves every version. So an
application with only one generation of its model writes nothing, and nothing changes for it.

Two things are worth knowing before you write a version there. First, the version the extension reports
is the version your BPMS counts. What you write is compared to that, not to a version you show
somewhere. Second, an extension can only choose by a version it has. A Camunda 8 job carries the
version of its process. A Camunda 7 process definition knows it. An engine behind the
Process-Engine-API reports a version tag only if it fills one. If an extension reports no version, a
method which names one can never run. Your start says so for each such method and names the method and
the extension. Then either remove the version from your method, or ask the people behind the extension.

Unlike a `@WorkflowTask` method, a method of an extension does not take the version of the
`@BpmnProcess` of its class. It serves every version until it names one itself.

## What the start says about them

For every extension, workflow module and BPMN process, your log has one line. It names the methods
which were wired and the keys each of them serves:

```
Extension 'business-cockpit' serves BPMN process 'LoanApproval' of workflow module 'loan' with these
@UserTaskDetailsProvider methods: 'com.acme.LoanService#reviewDetails' serves 'Activity_Review';
'com.acme.LoanService#everyTask' serves every element of the BPMN process. Of the keys an invocation
offers, the first one a method serves wins; a method serving every element runs where none of them is
served.
```

Read it when a method you have written is never called. Either the method is not in the line, and then
it was not found. Or it is in the line under a key which the extension never offers.

## What an extension may do to your workflow aggregate

A handler which an extension calls gets your workflow aggregate and may change it. VanillaBP saves it
afterwards. So the extension is a second writer on an aggregate which your own code writes too. If your
aggregate has no version attribute, a lost write goes unnoticed. Your application start warns about
this once per BPMN process. The page
[Two writers on one aggregate](Workflow-aggregates#two-writers-on-one-aggregate) shows the ways out.

An extension whose handlers never write can say so. Then there is no warning, and nothing is saved. So
if you do see a warning, it is about an extension which may really write.

## If you are building an extension: which BPMS holds this workflow

Ask this before you talk to a BPMS about a running workflow. During a [migration](BPMS-migration) the
answer is different per workflow. So if you always address the adapter with the first priority, you
are wrong for every workflow which has already moved. Both platforms give you a `WorkflowElection`
bean. It runs the same election which every operation of VanillaBP runs.

`adapterIdOfWorkflow` answers which adapter holds the workflow. `locationOfWorkflow` answers the same,
plus the BPMS's own id of that workflow, because both stand in the same row. VanillaBP writes a record
for every task delivery and keeps the workflow id next to the adapter id. `null` as the workflow id
means nobody knew one. That is a normal answer.

Write that id into your own records, print it next to ours, and hand it back to VanillaBP later. Do
not send commands to the engine with it. The shape of that id belongs to the adapter. If an extension
talks to a cluster behind the back of the adapter, VanillaBP promises nothing any more. And do not read
an id which is not null as "this workflow is still running". The record is history. The election is
the answer about now.

Before you call either of them, know about the waiting. A hint may say that an adapter holds the
workflow, while the read model of that adapter has not caught up yet. A read model is the copy of the
data which the BPMS answers queries from. In that case the election waits until the window of that
adapter is over, because nobody asks the question again for an extension. On a Camunda 8 cluster this
window is ten seconds. If an extension asks this inside a transaction of the application, it holds
that transaction, its database connection and its locks for as long as the wait lasts.

Most of the time nothing is waited for. Both methods first read the row VanillaBP writes when a
workflow starts. That row names the adapter which started the workflow, and a workflow does not change
its BPMS. So if that adapter is still configured for the workflow, the adapter and the workflow id of
the row are the answer. No BPMS is asked. For the same reason, the two methods do not throw after the
workflow ended, as long as the row lives (`vanillabp.delivery.workflow-start-retention`). The waiting
above happens only for a workflow without such a row. That is a workflow started before you upgraded,
one whose row is older than its keep period, or one whose adapter reports no workflow id.

### Where a workflow is

`workflowIdOf` answers the id of the workflow and nothing else. It runs no election. No BPMS is asked,
nothing is waited for, and nothing is thrown. Use it when you want the id for a report of your own.
If you are about to talk to an engine, use the methods above instead. Only that case has to pay for
the waiting.

It reads what VanillaBP has stored: the row written when the workflow started, and the rows of the
task deliveries of that workflow. So it answers from the moment the workflow exists. In that same time
window, a BPMS which answers from a read model reports nothing at all. The id is the one of the
workflow your AGGREGATE is. On a BPMS with call activities, that is the outermost instance.

An empty answer covers several situations and does not tell them apart:

- this application never started that workflow
- the start happened before you upgraded
- your adapter names no id
- the period `vanillabp.delivery.workflow-start-retention` passed
- there is no store for that aggregate
- the BPMN process is not part of this application

So empty means "VanillaBP does not know". It never means "there is no such workflow". What the
section above says about what you may do with the id holds here as well.

`workflowStartOf` reads the same rows. It answers the id together with the version of the process the
workflow runs on, and with the adapter which started the workflow. A workflow does not change its
BPMS. So that adapter holds it until its end, and you learn it here without an election. Use it where
you show details per version. It is empty exactly where `workflowIdOf` is empty. An empty version
inside an answer means one of two things, and `versionsAreReported` tells you which. If it is `true`,
the adapter of that workflow reports versions, and the version may still come. A later report of the
same start brings it. So does a task of that workflow which waits for your application. If it is
`false`, the BPMS has no versions, and you would wait forever.

### The open user tasks of a workflow

`openUserTasksOf` answers the user tasks of the workflow which VanillaBP handed to your application
and which nobody has completed or cancelled yet. Like `workflowIdOf`, it runs no election. It reads the
rows of the task deliveries. So it answers right after a task was delivered, and you may ask it inside
a transaction of your application.

Each task names two ids. `workflowId` is the workflow your aggregate is, taken from the row written
when the workflow started. `subWorkflowId` is the instance the task runs in. For a task of the main
process both are the same. For a task of a called process, the second one is the instance which the
call activity created. Then `bpmnProcessId` and `processVersion` belong to that called process. If
there is no start row, `workflowId` is empty, but `subWorkflowId` is still there.

An empty list means "VanillaBP knows of no open user task". It does not mean "there is none". The list
is empty for a task delivered before you upgraded, for a store which cannot be read, and for a BPMN
process which this application does not serve. If you need a task which the list does not have, find
it in another way.

## If you are building an extension: which process variables your methods read

Some BPMS hand out only the variables which a subscriber named. A Camunda 8 job worker is one example,
and so is a subscription through the Process-Engine-API. If your contract allows `@TaskParam`
(`CoreHandlerParameter.TASK_PARAM`), you have to name those variables before the first event arrives.
Ask `ExtensionHandlers` for them:

```java
final var names = extensionHandlers.taskParameterNames(
    UserTaskDetailsProvider.class,
    workflowModuleId,
    bpmnProcessId,
    List.of(elementId, taskDefinition));
```

Pass the keys in the same order as you pass them to `HandlerCall`. VanillaBP walks through them the
same way as for an invocation, but for every version of the BPMN process at once. If a method names the
first key for every version, the walk ends there. If not, the later keys count too, and at the end the
method which serves every element. The answer is the union of what those methods read, because the
event has to carry what any of them reads. Sometimes several methods split the versions of one key
between them. Then the method which serves every element counts, although it may never run. So you may
fetch one variable too many, but you never miss one.

The answer is per workflow module and BPMN process, like the one which the adapters of VanillaBP get
for `@WorkflowTask` methods. It names exactly the `@TaskParam` parameters which VanillaBP binds, sorted
and each only once. A parameter which one of your own binders claims is not in the answer. Neither are
multi-instance values.

## If you are building an extension: what runs when

An extension is deployed next to the adapter of the BPMS, and both work on the same BPMN model. So
there is one order to know, and VanillaBP promises it:

**The adapter runs before every extension.** It has wired a BPMN process before any extension sees
that process. It is processing workflows before any extension is started. Shutdown is the other way
round: extensions are stopped first and the adapters last. So nothing is stopped while something else
still feeds it.

Build on this, not on a position. Add what you need relative to what the adapter already put there.
On Camunda 8, the Business Cockpit adds its `creating` listener after the last `creating` listener. It
adds its other listeners after everything else, including the `canceling` listener of VanillaBP. On
Camunda 7 there is `Camunda7EngineCustomizer.parseListenersAfter`. There is also
`parseListenersBefore`, for the rare case where you must see an element before the adapter touched it.
The Process-Engine-API has no listeners and nothing to put in order. If an extension has to run before
the adapter, it says so and gets its own entry point. Do not try to arrange this with a number.

**The order of two extensions among themselves is not promised.** They are sorted by the order which
each of them asks for. Two extensions which do not know each other cannot agree on a number. So if two
of them ask for the same number, they run in the order in which the platform happened to collect their
beans. Nothing promises that this order stays. This is why VanillaBP has no first or last position for
anybody to claim. A relative hook needs no agreement between two extensions. A number does.

Two extensions may have a handler for the same event, and both may let the aggregate be saved. Then
the order is not the only thing you do not get. This pair is covered in
[Two writers on one aggregate](Workflow-aggregates#two-extensions-against-each-other).

**Whatever you do to the BPMS goes through the adapter's own API.** Everything above belongs to
VanillaBP and is the same on every BPMS. The rest is not. The adapter of each BPMS has a page for it,
so read that page before you talk to an engine yourself. On Camunda 8 that is
[Extending the adapter](https://github.com/vanillabp/camunda8-adapter/wiki/Extending-the-adapter).
The most expensive part to miss there is opening a job worker. A worker of yours goes through three
calls of the adapter. One is for the counters an operator reads. One is for the lease which the
application configured. The third one counts your worker among the connections which that client
holds. If you skip the last one, the startup check of the adapter misses exactly the connections which
take your application over the limit.

## If you are building an extension: work for after the commit

Your extension may have to send something somewhere else. That does not belong in the transaction your
handler runs in. The remote call may succeed while the transaction rolls back. Then you have reported
something which never happened. VanillaBP has a transaction outbox for exactly this case. A
transaction outbox is a store which records the work inside the transaction and runs it after the
commit. An extension uses the same outbox which the platform uses for its own two-phase calls. Phase
one is the transaction your handler runs in. Phase two is the moment after its commit. So the names say
when work runs, not who runs it. A call to a BPMS is one kind of phase-two work, and your own operation
is another.

You register an operation of your own, with a name in your namespace (`my-extension:NOTIFY`). After
the transaction is committed, you get its calls back in a handler of yours. The store writes the entry
in the transaction of the caller. So the entry exists if and only if the work it belongs to was
committed. The store retries your handler until it succeeds.

A call carries identifiers: the workflow module, the BPMN process, the workflow aggregate and the
arguments you put on it. Sometimes you need the state which your extension saw at the moment it planned
the call, because the receiver wants that state and not the one an hour later. Then pass it as a
payload:

```java
PhaseTwoCall.of(MY_OPERATION, workflowModuleId, bpmnProcessId, aggregateId, null, args, bytes);
```

The bytes are yours. VanillaBP stores them and hands them back to your handler unchanged. It reads
nothing in them. So the format is up to you and whoever receives them. A payload is at most one
mebibyte, and this limit is the same on every store. So an application does not discover a smaller
limit when it moves from one database to another.

The bytes do not travel in the outbox entry itself. They lie in a separate store next to it, written
in the same transaction, and the entry names them. This costs one read per dispatch attempt of a call
which carries a payload. It costs nothing for a call without a payload, because such a call writes no
row either. If the extensions of an application never pass a payload, its payload store stays empty.
The bytes are removed once the entry has been dispatched.

### A younger call takes the place of one still waiting

Two calls of one operation and one workflow collide while the first one waits for its dispatch. The
outbox merges them into one. You choose which of the two survives.

By default, the call planned first survives, and the second `schedule` answers `false`. That is right
for a call which only names an operation, because the dispatch reads whatever it needs when it runs.

It is wrong for a call which carries a payload. A payload is a state, and the older entry holds the
older state. In that case say so, and the youngest call takes the place of the waiting entry instead:

```java
outbox.scheduleReplacingWhatIsStillWaiting(
    PhaseTwoCall.of(MY_OPERATION, workflowModuleId, bpmnProcessId, aggregateId, null, args, bytes)
        .replacingWhatIsStillWaiting());
```

The waiting entry keeps its key and gets your younger call, payload included. This happens in the
transaction in which you plan the call. The bytes of the replaced call are removed with it. So the
store holds one payload per waiting entry, however often you report. If your receiver is down for ten
minutes, the user gets one message per workflow afterwards, not ten.

One entry is not replaced: the one which a dispatch has already taken. That one runs to its end, and
your younger call becomes an entry of its own. So your handler is called twice, and the second call
carries the younger state. There is no way around this. The dispatch may already have reached your
receiver, and taking the work away from it would mean a report which nobody sent. If two reports of
one state are one too many for your receiver, keep the younger one by its timestamp.

The operations which VanillaBP owns cannot ask for this. They write to the BPMS and read what they need
when they run. So a younger call has nothing to bring along for them. If you try it on one of them, it
is refused right where you try it, with a message which says why.

An outbox store of your own has to learn this. Implement
`PhaseTwoOutbox.scheduleReplacingWhatIsStillWaiting`, let `canReplaceWhatIsStillWaiting` answer `true`,
and never replace an entry which a dispatch has taken. A store which does not implement it keeps the
older state and writes a warning which names the store.

So an extension which plans such calls asks before it needs the answer.
`PhaseTwoOutboxResolver#whyTheStoresCannotReplace(name)` names every store which cannot replace, and
says what to implement. Ask it in `wireBpmn`, and refuse the start with the answer through the
`StartupReport` bean. On Spring Boot the start is over before `startWorkflowProcessing` runs, so a
refusal from there would only be written to the log. An application whose extensions never plan such
calls starts with any store.

## If you are building an extension: a workflow found suspended

An adapter may find a workflow suspended in its BPMS when the application answers one of its tasks.
In phase one the application gets a `WorkflowSuspendedException`. In phase two the outbox entry waits.
Just before that, VanillaBP calls `workflowFoundSuspended(found, processingContext)` on your
`ExtensionWiringService`. The default does nothing, so only an extension which cares overrides it.

You hear it only from an adapter which matches your model and context types, the same rule as for
the start, and you get the same processing context. The `SuspendedWorkflowFound` names the adapter id,
the workflow module, the process, the aggregate id, the BPMS' own id of the workflow, the task, when
the adapter found it, and whether it was a refused call (`CALL`) or a waiting outbox entry
(`WAITING`). A waiting entry tries again every 30 seconds on Camunda 7 and Camunda 8, and each attempt
is reported, so filter out the repetitions yourself. Who suspended the workflow and when is not part of
it. Ask your BPMS.

The call runs on the thread of the caller, maybe inside a transaction which rolls back right after it.
So do three things only: look at the record, hand it to a thread of your own, and return. Do not write
in that transaction and do not call the BPMS. If you throw, VanillaBP logs it and goes on. The
application gets exactly what it would have got without you. Nothing stores the event, so keep a check
of your own if you must not miss a suspension. The Business Cockpit on Camunda 8 does it this way: it
reports the suspension at once and still checks every hour whether the workflow was resumed.

Signals and messages sent to a suspended workflow are not reported, because no adapter refuses them.
The worker of a synchronous `@WorkflowTask` method on Camunda 8 does not report either, because it
does not ask why the cluster refused its completion.
