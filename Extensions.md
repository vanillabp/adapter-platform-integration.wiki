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
1. [If you are building an extension: what runs when](#if-you-are-building-an-extension-what-runs-when)<br>
   The order VanillaBP promises, and the order it deliberately does not.
1. [If you are building an extension: work for after the commit](#if-you-are-building-an-extension-work-for-after-the-commit)<br>
   The outbox of VanillaBP is yours too, and it has two ways of carrying the state you saw.

## Methods of yours which belong to an extension

An extension brings an annotation of its own and you put it on a public method of a
`@WorkflowService` class. The Business Cockpit's details providers are such methods. VanillaBP finds
them while your application starts, and when the extension's event happens it loads the workflow
aggregate, binds the parameters, calls your method and saves the aggregate, all in one transaction.
Those are the steps a `@WorkflowTask` method goes through, which is why the two kinds of methods can
stand next to each other in one class.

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

## If you are building an extension: work for after the commit

Something your extension has to send somewhere else does not belong in the transaction your
handler runs in. The remote call may succeed while the transaction rolls back, and then you have
reported something which never happened. VanillaBP has a transaction outbox for exactly that, and
an extension uses the same one the platform uses for its own two-phase calls.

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

### The other way: the aggregate as it was

A payload is exact and it costs space. Where the state you want to report is large, or expensive
to build, there is a second way, and it needs no bytes: ask to see the workflow aggregate as it
was when you planned the call.

```java
var auditingId = context.getAuditingId(workflowAggregate);   // while your transaction is open
outbox.schedule(
    PhaseTwoCall.of(MY_OPERATION, workflowModuleId, bpmnProcessId, aggregateId, null, args)
        .askingForTheStateOfTheEvent(auditingId));
```

```java
// in your handler, when the call is dispatched
var asItWas = context.loadWorkflowAggregate(call.workflowAggregateId(), call.auditingId());
```

This works where the application keeps a history of its aggregates and says so, through the two
auditing methods of
[its persistence](Workflow-aggregates#aggregate-persistence). In an application which keeps
none, `getAuditingId` answers `null`, a call carrying `null` asks for nothing, and your handler
is served the aggregate as it is at that moment. So you may always ask, and what you get is the
best the application can give.

Where the state was there and is gone, because the auditing cleaned it up while your entry
waited, VanillaBP loads the current one and writes a warning naming the aggregate and the id.
Your report goes out with newer values rather than not at all.

Asking costs nothing when nobody asks: a call without an auditing id reads no history, which is
what keeps this affordable in an application whose entries are of both kinds. And the operations
VanillaBP owns cannot ask at all - they write to the BPMS, and the BPMS hears what the aggregate
says now. Trying it on one of them is refused where you try it, with a message saying why.
