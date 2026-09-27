Compensation undoes work a workflow already finished. A booking which was made is cancelled again, a
payment which went through is refunded. BPMN draws that as a handler activity next to the activity it
undoes, and the model decides when the handler runs. VanillaBP adds nothing to it: the handler is an
ordinary [workflow task](Workflow-tasks), and there is no API of ours to call for it.

1. [A compensation handler is an ordinary workflow task](#a-compensation-handler-is-an-ordinary-workflow-task)<br>
   What the deployment does with it, and what your application owes it.
1. [What the handler is given](#what-the-handler-is-given)<br>
   The aggregate as it is now, and why there is no snapshot of what it was.
1. [The order is the engine's answer](#the-order-is-the-engines-answer)<br>
   What the specification asks for, and why VanillaBP promises nothing about it.
1. [What VanillaBP does not bring](#what-vanillabp-does-not-bring)<br>
   The call which does not exist, and the check which does not run.

## A compensation handler is an ordinary workflow task

A compensation handler in the model is an activity like any other, marked as one which compensates and
attached to a compensation boundary event. Every adapter reads it as the service task it is: the
deployment collects it with the other tasks of the process, the
[wiring validation](Workflow-tasks#wiring-validation-at-startup) asks for a `@WorkflowTask` method for
it, and that method runs under the [execution contract](Workflow-tasks#the-execution-contract) every
other handler runs under.

```java
@WorkflowTask
public void cancelBooking(final Ride ride) {
    ride.setBookingCancelled(true);
}
```

Nothing in that method says it compensates. The model says it, and the method is wired by the same
convention as the rest. The other side of it is that a model which draws a compensation handler and an
application which has no method for it do not start together, the same way as for any task nobody
serves.

A handler which throws behaves as every handler does: `TaskException` completes the activity with a BPMN
error, and anything else rolls the transaction back and leaves the retry to the BPMS. Where the BPMS is
a remote one, a repeated delivery is answered from the
[delivery record](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again) rather than run
twice.

## What the handler is given

The workflow aggregate, loaded by its id at the moment the handler is delivered. That is the state the
workflow has reached by then, not the state it had when the compensated activity finished.

BPMN sees this differently. The specification takes a snapshot of the activity's data when the activity
completes and hands that snapshot to the handler. VanillaBP has no snapshot, because it has no process
data to take one of: the aggregate is your application's, and your application decides what stays in it.
Where the undoing needs a value the original activity worked with, keep that value in the aggregate. A
booking number written down when the booking was made is what cancels it later.

## The order is the engine's answer

The specification is precise here. Default compensation runs the handlers in the reverse order of the
activities which produced them, and it spells out what reverse means for a sequence flow and for the
instances of a multi-instance activity.

VanillaBP promises none of that. The order is what the engine underneath does, the engines differ, and a
promise we cannot keep on every BPMS is not one we make. Two consequences are worth knowing before you
model a long chain of compensations. The handlers may run at the same time rather than one after the
other, which makes them [two writers on one aggregate](Workflow-aggregates#two-writers-on-one-aggregate).
And an undoing which only works in one order has to be drawn in that order, rather than left to a single
throw event which compensates everything at once. Which of this your BPMS does is on its adapter's *Deviations* page, and the
[Camunda 8 one](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Deviations)
says what was measured against a cluster.

You do not have to find that out in production. A throw event which starts more than one handler leaves the
workflow with a token per handler, and where the workflow aggregate of that process has no version attribute
the [startup report](Workflow-aggregates#what-vanillabp-does) names the process, the throw event and the
handlers it starts, next to the ways out it offers for a parallel gateway. A throw event which undoes a single
activity is not named, because the workflow holds one token then. Camunda 7 is named all the same although it
starts the handlers one after the other: a handler which waits, a user task among them, keeps its token while
the next handler is started, and two such handlers are completed by your application in two transactions which
may overlap.

## What VanillaBP does not bring

There is no call on `ProcessService` which triggers a compensation. It starts where the model starts it,
at a compensation throw event, and your application takes part in it by serving the handler.

There is also no check at startup which holds a model with compensation against the BPMS you chose. The
constructs a BPMS cannot run are refused by the BPMS, and what it runs differently from another one is
on its *Deviations* page. That page is worth reading before you rely on compensation, because this is
the path a workflow takes on a bad day, and a bad day is a poor moment to find out.
