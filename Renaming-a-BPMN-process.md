Renaming a BPMN process is ordinary refactoring in your source tree, and it is the one rename which
reaches into your BPMS. The old `bpmnProcessId` stays there with every version ever deployed under it
and with the workflows still running on them, while your software brings only the new name. This page
is the recipe for doing it without leaving those workflows behind.

1. [What your BPMS keeps](#what-your-bpms-keeps)<br>
   Why a deployment under a new id changes nothing about the old one.
1. [Declaring the old id](#declaring-the-old-id)<br>
   The one annotation which carries the whole thing.
1. [Two ways to end the rename](#two-ways-to-end-the-rename)<br>
   Keeping the old model for a while, or letting it go - and what each costs.
1. [What the start says afterwards](#what-the-start-says-afterwards)<br>
   The lines about the old id in your log, and what each of them asks of you.
1. [Versions are counted per process id](#versions-are-counted-per-process-id)<br>
   The trap of the rename, and where a version range and `outfaded-versions` belong because of it.
1. [When the old id can go](#when-the-old-id-can-go)<br>
   How you learn that the last workflow of it has ended.
1. [What a rename does not change](#what-a-rename-does-not-change)<br>
   Starting workflows, scoping, and what VanillaBP will not do for you.

## What your BPMS keeps

A BPMS knows a process by its id and counts the versions of that id upwards. Deploying a model under a
new id therefore creates a NEW process at version 1; it does not rename anything. Everything deployed
before is still there under the old id, and so is every workflow which was started on it: they run on,
they wait for their messages, and the BPMS delivers their next task to your application under the old
id.

Your source tree knows nothing about it any more, and that is the whole problem. Without the
declaration below, the deliveries of those workflows arrive for a process no `@WorkflowService`
answers for, and [the startup check for old versions](Workflow-tasks#the-versions-your-bpms-still-holds)
does not look at the old id either, because your application deployed nothing under it.

## Declaring the old id

One annotation says that your class answers for both names:

```java
@WorkflowService(
        workflowAggregateClass = OrderApproval.class,
        bpmnProcess = @BpmnProcess(bpmnProcessId = "OrderApproval"),
        secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "order_approval"))
public class OrderApprovalService {

  @WorkflowTask
  public void checkCredit(final OrderApproval order) { ... }

}
```

VanillaBP registers the handler methods of a class under EVERY id it declares, so a task of a workflow
started under `order_approval` finds the same methods as one of `OrderApproval`. The workflow aggregate
is the same class, the `ProcessService` is the same bean, and your business code does not learn that
there ever were two ids.

Name the versions of the old id where the two generations of your model need different handlers:

```java
        secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "order_approval", version = "1-3")
```

`version` on a declaration is the fallback for every handler method of the class which names none, per
declaration, which is what [one class per generation of the model](Workflow-tasks#one-class-per-generation-of-the-model)
describes. Read the numbers off your engine (Camunda 7: the process definitions of that id; Camunda 8:
a process definition search) or leave the attribute out, in which case the methods serve every version
the BPMS holds under the old id.

A task which only the OLD model has needs a method of its own, and its version range is what says so:

```java
  @WorkflowTask(taskDefinition = "assessRiskManually", version = "1-3")
  public void assessRiskManually(final OrderApproval order) { ... }
```

Such a method matches no task of the model you deploy now, and the start does not complain about it -
serving a version the BPMS still holds is what it is for.

## Two ways to end the rename

The declaration is the same either way. What differs is whether the old model stays in your resources
while its workflows finish.

**Deploy both models until the old workflows have ended.** Rename the process in a COPY of the BPMN
file and keep the old file next to it, so your workflow module deploys `order_approval` and
`OrderApproval`. Everything is wired on every BPMS, because both processes are deployed: the tasks of
the old workflows reach your methods exactly as they did before, new workflows start under the new id,
and the only thing you carry is a BPMN file you know you will delete. This is the way which asks nothing
of your BPMS and nothing of this page, and it covers the one case the second way does not.

**Let the old model go and keep the declaration.** Delete the old BPMN file and declare its id, as
above. Nothing is deployed under the old id any more, and the workflows still running there are served
by what your adapter does with the declaration:

| BPMS | The tasks of the old workflows | The check of the old versions |
|---|---|---|
| Camunda 8 | served. Where a job type carries no process id the workers of your deployed processes fetch those jobs anyway; under `name-clash-avoidance: use-prefix` the adapter opens one worker per task definition you declare for the old id, and it reads the models the cluster holds under it, so a task inside a multi-instance element gets its iteration context. One case stays out, see below | reported |
| Camunda 7 | served. The engine evaluates the model a workflow was started with, so the adapter reads the models the engine still holds under the old id and wires their tasks | reported |
| bpm-crafters Process-Engine-API | not served: the API offers no way to read the models the engine holds, and the start warns once per declared id (gap 23 of that adapter's GAPS.md) | not reported |

Both adapters say while your application starts what they wired for a declared id, so you read it
before the first of those workflows reaches a task rather than afterwards.

One case on Camunda 8 is not covered, because a worker there subscribes to a NAME: a
`@WorkflowTask(id = "Activity_...")` method names no task definition at all, so no job type can be
composed for it, and the start says so. For that one, take the first way and deploy both models for a
while. On Camunda 7 it does not apply: the models are read from the engine, so the elements are there.

Two more things follow the workflows across the rename, on both Camunda adapters. A message a waiting
workflow needs is accepted by `correlateMessage` even where only the OLD model declares its name: the
check reads the models the BPMS holds for the ids your application declares, not the models this
application version deployed, and it refuses a name only after reading them again in that very call.
And where the BPMS itself keeps starting workflows under the old id - Camunda 7 fires the old model's
timer starts and matches its signal subscriptions for as long as the definitions exist - those starts
stay full VanillaBP workflows: `@WorkflowStartedByBpms`, the tasks and `@WorkflowEnded` all reach your
methods. Take the timer respectively signal start out of a last deployment under the old id where that
is not what you want.

## What the start says afterwards

Every verdict of the check for old versions now applies to the old id as well. On the first start after
the rename you should see the count of what is still out there:

```
INFO  4 workflow(s) still run on BPMN process 'order_approval' (workflow module 'order-approval'), which
      this application does not deploy any more - adapter 'camunda8' holds 3 version(s) of it: 1, 2, 3.
      They keep being served because a @WorkflowService declares that id (secondaryBpmnProcesses), which
      is how a renamed BPMN process stays served, so this is not a defect. [...] The number falls to zero
      as they end, and it is what tells you when the declaration and the methods serving it can go.
```

Nothing is wrong there, and the number is worth watching: it is what tells you when the rename is over.
Two other lines are worth acting on:

- a task definition of an old version which NO method of yours serves is a warning, and an error naming
  how many workflows are on that version where some still are. Each of them walks into an incident at
  its next such task, which is exactly what this check exists to say before it happens. Add a method
  whose version range covers that version, or [declare the version obsolete](Workflow-tasks#declaring-versions-obsolete);
- a declared id the BPMS holds NO version of at all is one warning naming the ids your module deploys.
  After a rename that is the good news - see [below](#when-the-old-id-can-go) - and before the last
  workflow ended it means the id is misspelled;
- one line per declared id from your adapter, saying what it wired for it: the workers Camunda 8 opened
  for the job types of the old id, the versions Camunda 7 read the models of, or that nothing had to be
  opened because the deployed processes reach those jobs anyway. A line saying that something cannot be
  reached is the one to act on, and it names what to change.

Where a BPMS cannot be asked about the versions of a process, the old id keeps being served exactly as
described above and only the reports stay silent. What each BPMS can tell is in
[what this costs, and what a BPMS has to support](Workflow-tasks#what-this-costs-and-what-a-bpms-has-to-support).

## Versions are counted per process id

This is the trap of a rename. `order_approval` holds versions 1, 2 and 3, and `OrderApproval` starts at
1 again, so version 2 of the old id and version 2 of the new one are different models which happen to
have the same number. Two consequences:

**A numeric range belongs to the declaration it stands on.** A method's own `version` applies to every
process the method serves, the old id included, so `version = "1-3"` also covers the versions 1 to 3 of
the new id. Where that matters, put the range on the `@BpmnProcess` declarations, since each of them
carries its own, and let the methods inherit it.

**`outfaded-versions` for the old versions belongs under the old id**, at the workflow level:

```yaml
vanillabp:
  workflow-modules:
    order-approval:
      workflows:
        order_approval:               # the OLD id
          adapters:
            camunda8:
              outfaded-versions:
                - "1-3"
```

The same specification written at adapter level would cover version 1 of the new id as well, and since
that is the version your start just deployed, the application would refuse to start and say so. Note
that configuring a workflow key for an id no BPMN resource of the module carries produces a warning of
its own; it names the declared id as one of the two cases where that is intended.

## When the old id can go

The rename is over when nothing runs under the old id any more. Two lines of your log say it: the count
above disappears, and once your BPMS has forgotten the definitions themselves - an operator deleted
them, or the engine's history cleanup did - the declared id is reported as one the BPMS holds nothing
under. Then remove the secondary declaration together with the methods you kept for it, and the next
start is quiet.

You do not have to wait for the workflows if you would rather not serve them any longer. Fading the old
versions out as shown above stops VanillaBP from asking for methods, and
`outfaded-versions-in-use: FAIL` turns the workflows still running on them into a start which refuses
to come up rather than a report you might miss.

## What a rename does not change

- **Starting a workflow.** `startWorkflow` always starts the process of the primary declaration, so new
  workflows begin under the new id from the first start onwards. The old id serves what is already
  running and nothing else.
- **The scope of your identifiers.** Whether your workflow module reaches the BPMS with a prefix or with
  a tenant of its own is [name-clash avoidance](Workflow-modules#how-name-clashes-are-avoided) and
  applies to the old id like to every other one. A rename is not a [BPMS migration](BPMS-migration) and
  needs no configuration change.
- **What the BPMS holds.** VanillaBP deletes no process definition and migrates no running workflow to
  the new id. Both are decisions with consequences your operator owns, and the tools of your BPMS are
  where they are made.
- **Finding a rename by itself.** VanillaBP asks your BPMS about the ids your application declares, and
  about nothing else. Reading every definition a tenant holds would mean reading the processes of other
  applications, so a rename you do not declare stays invisible.
