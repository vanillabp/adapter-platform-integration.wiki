Your business code meets two Java APIs of VanillaBP, and they point in opposite directions. The
[SPI for Java](https://github.com/vanillabp/spi-for-java) is the one your code calls and is annotated
with, `@WorkflowTask` and `ProcessService` for instance. The business SPI is the other direction:
interfaces your code implements so that VanillaBP calls it, for the few places where the framework
needs something only your application can know, starting with where a workflow aggregate is stored
and what a transaction around it is.

Nothing on this page is mandatory. An application whose aggregates live in a persistence VanillaBP
already supports implements none of these interfaces and never sees them.

1. [Why it is an artifact of its own](#why-it-is-an-artifact-of-its-own)<br>
   Why these interfaces are not part of the SPI for Java, although business code implements them.
1. [What you can implement](#what-you-can-implement)<br>
   The five contracts, and the page which explains each of them.
1. [How it reaches your build](#how-it-reaches-your-build)<br>
   The support modules, and why a workflow module depends on one of them.

## Why it is an artifact of its own

The SPI for Java is the API a business application writes against, and every entry of
[its decision log](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md) is a promise to
that application. It has a release line of its own and version 2 of the platform did not move it: a
workflow module compiles against the same artifact it did before.

The business SPI describes contracts of the runtime which calls them. An outbox and a log of processed
deliveries exist because of how VanillaBP works inside, they grow with it, and so they are released with
the platform integration, under `io.vanillabp:vanillabp-integration-spi`. Putting them into the SPI for
Java would tie the API business code writes against to every addition the runtime makes, and would show
a workflow module interfaces it has no reason to know about.

The artifact is named *integration SPI* and this wiki calls it the *business SPI*, which is the name
that says who implements it: your application, in contrast to the *adapter SPI* implemented by a
[BPMS adapter](BPMS-adapters). All of it lives in the package `io.vanillabp.integration.spi`.

## What you can implement

| Interface | What you take over | Explained on |
|---|---|---|
| `AggregatePersistenceAware<A>` | loading and saving an aggregate in a persistence VanillaBP does not know, an event store or a ledger for instance | [Workflow aggregates](Workflow-aggregates#aggregate-persistence) |
| `TransactionRunner`, `TransactionRunnerAware<A>` | the unit of work VanillaBP wraps around everything it does with one aggregate, where the platform's transaction does not reach the store | [Workflow aggregates](Workflow-aggregates#aggregate-persistence) |
| `PhaseTwoOutbox`, `PhaseTwoOutboxAware<A>` | the store carrying a planned BPMS call across your commit, if you have outbox infrastructure already | [Spring Boot](Spring-Boot-integration#configure-the-transaction-outbox), [Quarkus](Quarkus-integration#configure-the-transaction-outbox) |
| `TaskDeliveryLog`, `TaskDeliveryLogAware<A>` | the record which keeps a redelivered task from running your handler twice | [Workflow tasks](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again) |
| `WorkflowAdapterCache` | remembering which BPMS holds a workflow, in a cache your cluster shares | [BPMS migration](BPMS-migration#the-election-cache) |

The `*Aware<A>` variants answer the same question per aggregate instead of for the whole application,
which is what an application with more than one kind of persistence needs. The most specific
implementation wins, and the aggregate class an implementation names may be a superclass or an
interface, so one bean can serve a whole workflow module.

The election cache is a business SPI on purpose, rather than something internal: it is the recommended
answer where asking the BPMS becomes the bottleneck of a cluster, and that answer has to be the
infrastructure the application already runs
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#25-a-workflow-is-located-by-asking-not-by-a-registry).

A few more types sit in the same artifact, `Election`, `PhaseOperation`, `PhaseTwoCall`, `StoredKey`.
They are the plumbing an outbox store of your own has to speak and are documented where they are
needed; a workflow service never touches them.

## How it reaches your build

You add no dependency for it. Both platform support modules bring the artifact transitively:

- `io.vanillabp:vanillabp-spring-boot-support` on [Spring Boot](Spring-Boot-integration#add-the-required-dependencies-to-the-correct-mavengradle-modules)
- `io.vanillabp:vanillabp-quarkus-support` on [Quarkus](Quarkus-integration#add-the-required-dependencies-to-the-correct-mavengradle-modules)

A support module is what a pure [workflow module](Workflow-modules) depends on, and its job is the
compile-time surface: the VanillaBP APIs the module needs to compile, and deliberately not the API of
any BPMS, so the hexagonal architecture cannot be violated by accident. It is a plain library on both
platforms, carrying no platform infrastructure, which is why the application module needs the adapter
(Spring Boot) respectively the core extension and the adapter (Quarkus) on top of it.

In the module which builds the application the artifact arrives anyway, through the adapter on Spring
Boot and through `vanillabp-quarkus-integration` on Quarkus. Its version is managed by
`io.vanillabp:vanillabp-bom` in either case, so a `<version>` is never written out.
