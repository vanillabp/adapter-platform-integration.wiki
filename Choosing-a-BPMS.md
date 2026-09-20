Most applications arrive here with the engine already decided, and then the [adapter](BPMS-adapters) for it is all
you need. This page is for the other case: you found VanillaBP first and the engine question is still open.

Your business code does not depend on the answer. What the [SPI](https://github.com/vanillabp/spi-for-java)
promises is the same on every BPMS, and so is everything else in this wiki. What differs is what the engine can
tell VanillaBP, what it costs to operate, and what your BPMN model has to look like. That is what the table
compares, and every cell links the page which carries the detail.

Nothing here is a recommendation. Picking one and moving to another later is what
[BPMS migration](BPMS-migration) is for, so this is a first decision rather than a final one.

1. [What differs](#what-differs)<br>
   A row-by-row comparison of what each engine can tell VanillaBP and what it asks of your application.
1. [I have a Camunda 7 in production](#i-have-a-camunda-7-in-production)<br>
   What adding VanillaBP to an existing embedded engine means, and what it does not change.
1. [I run a Camunda 8 cluster](#i-run-a-camunda-8-cluster)<br>
   The one decision to take before you build anything, and what follows from the cluster being remote.
1. [I want to start without an engine](#i-want-to-start-without-an-engine)<br>
   The adapter with no infrastructure at all, and the list to read before it goes into production.
1. [And then?](#and-then)<br>
   Where to continue once the engine is picked.

## What differs

| | Camunda 7 | Camunda 8 | bpm-crafters Process-Engine-API |
|---|---|---|---|
| Where the engine runs | in your application's JVM, on your application's database | a remote cluster, SaaS or self-managed | behind an API you wire yourself; an in-memory fake by default |
| What it needs besides the adapter | a `DataSource` and a transaction manager; a [serialization format](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/What-becomes-of-a-shared-value) for nested shared values | the connection and credentials of a cluster the adapter can search | the engine beans of the Process-Engine-API |
| Maturity of the adapter | complete; Camunda 7.24 is pinned and its community edition is end-of-life | complete, one release line per cluster minor | experimental, mock-first, with a [longer deviations list](https://github.com/vanillabp/process-engine-api-adapter/wiki/Deviations) than the others |
| How a task is delivered | the engine's job executor, inside the engine's own transaction - on an engine datasource of its own, in a transaction VanillaBP opens | polling job workers, at least once | the Task Subscription API, at least once |
| Identity of a delivery | none while the engine shares your datasource, where none is needed: a redelivery proves nothing was committed. On an engine datasource of its own, the id of the job | the job key | the task id |
| Handlers have to be idempotent | not for delivery reasons, unless the engine runs on its own datasource and handles user tasks or works outside its transaction | yes | yes |
| When the shared aggregate values reach the BPMS | inside the engine transaction, before the activity is left | after your commit, with the command completing the task | after your commit, with the command completing the task |
| So a crash between commit and command | cannot leave the two apart | leaves the aggregate ahead of the BPMS until the outbox repeats the command | same |
| What becomes of a value the engine has no type of its own for | an object variable in the [serialization format](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/What-becomes-of-a-shared-value) you configure | [JSON](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/What-becomes-of-a-shared-value), which costs a decimal its scale and refuses a whole number above 2^64-1 | [whatever the engine behind the API does](https://github.com/vanillabp/process-engine-api-adapter/wiki/What-becomes-of-a-shared-value), which this adapter cannot say |
| Can the adapter tell that a workflow is unknown to it | yes, exactly, from the engine's own tables | yes, by searching the cluster, which is why it requires one it can search | no, the answer is always an optimistic yes |
| Reads lag behind writes | no | yes, bounded by `workflow-visibility-timeout` (10 seconds) | possible, depending on the engine behind the API |
| Keeping workflow modules apart | a tenant, prefixed identifiers, or nothing | a tenant (needs multi-tenancy enabled), prefixed identifiers, or nothing | prefixed identifiers or nothing; a tenant is not expressible |
| Age of a task nobody completes | not measured: the engine parks the execution and hands nothing out again | measured, and `async-task-max-age-action` can turn it into an incident | measured, and reported |
| What a model needs so a message correlates | nothing; with a [correlation id](Message-correlation#what-a-model-has-to-carry-so-it-correlates), a local variable at the waiting scope | nothing; with a correlation id, the subscription's correlation key expression | nothing at all |
| What correlating checks before your commit | that an execution waits for that message | that a deployed model declares the message name | nothing |
| Conditional events | yes, and a pushed aggregate re-evaluates them | do not exist in Camunda 8 | whatever the engine behind the API offers |
| A workflow the BPMS starts itself | yes, timer, signal and conditional start events | yes, timer and signal start events | refused while deploying |
| The end of a workflow | reported as `COMPLETED` or `CANCELED` | reported as `COMPLETED`, and as `CANCELED` from release line 8.10 on | not reported |
| Viewing a workflow | the engine's repository and history | the query API for the history, the definitions this deployment brought for the current version | what this boot deployed, without history |
| Version ranges of `@WorkflowTask` | numbers and version tags | numbers and version tags | tags only, and only of the task at hand |
| Two adapter ids of that type | an own datasource, or a `table-prefix` whose tables exist already | an own cluster, or one cluster at the price of a search per elected task | refused |

Three rows are worth reading twice, because they decide how much your own code has to carry.

**Whether the adapter can tell that a workflow is unknown to it** is the row a
[migration](BPMS-migration#adapters-which-can-only-guess) stands or falls on. An adapter which can only guess
answers "yes, I have it" for every workflow, so the election never reaches the BPMS behind it and the operation
goes to the wrong engine.

**The identity of a delivery** decides whether VanillaBP can answer a repeated delivery from its record or your
handler runs a second time, see [a repeated
delivery](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again).

**When the shared values reach the BPMS** is what an operator needs when a gateway right behind a service task
took the wrong branch, see [what is shared, and when](Workflow-aggregates#what-is-shared-and-when).

## I have a Camunda 7 in production

Then keep it and add VanillaBP: the adapter runs the plain engine in your JVM and on your datasource, and your
existing engine tables stay where they are. Two things to know. Camunda 7.24 is the last feature release and the
community edition is end-of-life, so this is a starting point rather than a destination, which is precisely what
the migration feature was built for. And operations which move a workflow forward run after your transaction
committed here too, not inside it, because an engine command which loses a concurrency conflict cannot be repeated
inside the caller's transaction; the
[adapter's wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Transactional-behavior)
explains what your code still gets answered synchronously.

## I run a Camunda 8 cluster

Then the adapter connects to it, and what it asks of the cluster is that it can be
[searched](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Deviations#the-cluster-has-to-be-one-the-adapter-can-search):
secondary storage on the cluster and credentials allowed to read what the adapter asks for. A SaaS cluster has
both. Everything else follows from the cluster being remote and eventually consistent: your handlers are called at
least once, an operation right after a start waits for the cluster to catch up, and the adapter version carries the
cluster minor it was built against
([release lines](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Home#which-release-line-to-use)).

## I want to start without an engine

The Process-Engine-API adapter is the one with no infrastructure at all: it talks to an in-memory fake unless you
wire a real engine behind it, which makes it the way to run a workflow module in a test or in a demo. It is
experimental, and its [deviations](https://github.com/vanillabp/process-engine-api-adapter/wiki/Deviations) are the
list to read before anything else goes into production on it: no workflow the engine starts itself, no push of a
changed aggregate, no history for a viewer.

It is also the adapter every future engine behind the Process-Engine-API arrives through, so a workflow module
written against it is not written against a dead end.

## And then?

Read the [adapter's own wiki](BPMS-adapters) for the keys to configure and what your BPMN model has to look like on
that BPMS. Its *Deviations* page is the honest list of what it cannot do, one sentence per gap.
