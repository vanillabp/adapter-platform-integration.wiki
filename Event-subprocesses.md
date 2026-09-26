An event subprocess sits inside a process and waits for its start event. No sequence flow leads into
it, so nothing in the drawing says when it runs. A timer going off starts it, or a message arriving, or
an error thrown inside the scope around it. What it then does to the rest of the workflow depends on one
attribute of that start event, `isInterrupting`.

Two things VanillaBP tells you about a workflow come from this construct, and they stand on pages far
apart. This page says what the construct is, so both make sense.

1. [The two forms](#the-two-forms)<br>
   Interrupting and non-interrupting, and what each does to the rest of the workflow.
1. [The tasks inside it are ordinary tasks](#the-tasks-inside-it-are-ordinary-tasks)<br>
   Which methods serve them, and which process they belong to.
1. [The non-interrupting form writes your aggregate twice](#the-non-interrupting-form-writes-your-aggregate-twice)<br>
   Why VanillaBP warns about it, and what the warning names.
1. [The interrupting form ends the workflow as completed](#the-interrupting-form-ends-the-workflow-as-completed)<br>
   What your `@WorkflowEnded` method is told, and what VanillaBP does with the open tasks.

## The two forms

The start event of an event subprocess is either interrupting or not, and BPMN draws the difference as a
solid or a dashed circle.

An interrupting one takes the scope around it away. The token which was waiting somewhere in that scope
is gone, the tasks which belonged to it are gone with it, and the event subprocess runs instead. At
process level that ends the workflow.

A non-interrupting one adds a token and leaves the rest of the workflow running. The classic case is a
reminder: while an approval task waits, a timer fires every other day and a second path sends the
reminder. Several instances of it may run at the same time, one per time the event arrived.

## The tasks inside it are ordinary tasks

A task drawn inside an event subprocess belongs to the process the subprocess sits in. Every adapter
reads it that way: it walks up from the element to the process which owns it, and the task is wired to a
`@WorkflowTask` method of the workflow service serving that process, exactly like a task on the main
path. There is no annotation for "this runs in an event subprocess", and the
[wiring validation](Workflow-tasks#wiring-validation-at-startup) asks for a method for it like for any
other task.

The workflow aggregate is the same one too. A handler in the event subprocess loads and saves the
aggregate of the workflow it belongs to, which is what makes the next point worth reading.

## The non-interrupting form writes your aggregate twice

Two tokens are two writers, and the second one arrives without anything in the drawing pointing at it.
While your approval handler works on the aggregate, the reminder handler does as well, and the
transaction which commits second writes back what it read when it started. Nothing reports the lost
write. [Two writers on one aggregate](Workflow-aggregates#two-writers-on-one-aggregate) is the long
answer, including the ways out.

VanillaBP looks for this while it deploys. Both Camunda adapters read the models they deploy, collect
the elements which can put a second token into a running workflow and hand them to the core, and a
non-interrupting event subprocess is one of them: a subprocess triggered by an event, with a start event
which does not interrupt. Where the workflow aggregate of that process carries no version attribute, the
core writes one warning for the process and names the elements it found. The element named is the
subprocess itself, not the tasks inside it, because the subprocess is where the second token comes from.

An adapter which cannot read its models reports nothing here, and nothing is guessed from the silence.
The Process-Engine-API adapter is that case, so the warning is one you get on the Camunda engines and
not there.

## The interrupting form ends the workflow as completed

A workflow ended by an interrupting event subprocess at process level reads like a cancelation and is
reported as `COMPLETED`. Both Camunda engines do that. On Camunda 7 an integration test holds it, and
that test also shows which element is reported with the end: the event subprocess, not an end event, so
an id coming out of `WorkflowEnd` is not always one. On Camunda 8 it stands on the adapter's
[Deviations](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Deviations) page.

That is also why VanillaBP does not read the kind of an end when it works out which tasks disappeared
with it. An end which completes the instance can still take an open task away, and this construct is one
of the two cases it happens in, so reading the kind first would skip exactly the cases the derivation
exists for. What your application is told, and when, is in
[when a workflow ends](Starting-workflows#when-a-workflow-ends) and in
[completing and canceling asynchronous tasks](Workflow-tasks#completing-and-canceling-asynchronous-tasks).
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#73-the-end-of-a-workflow-cancels-what-it-was-waiting-for-whatever-kind-of-end-it-was)
