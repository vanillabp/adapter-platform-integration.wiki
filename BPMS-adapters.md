A *BPMS adapter* connects VanillaBP to a concrete business process management system. Your business
code never depends on it: you add the adapter as a dependency, configure it below
`vanillabp.adapters.<id>` and reference it in `vanillabp.prioritized-adapters`. Everything else stays
identical across all BPMS. Several adapters may be active at the same time, which is the basis of
[BPMS migration](BPMS-migration).

1. [Available BPMS adapters](#available-bpms-adapters)<br>
   Which adapters exist, what each of them behaves like, and where its own documentation is.
1. [The dependency to add](#the-dependency-to-add)<br>
   The Maven coordinates per BPMS and platform, and why the VanillaBP BOM does not manage their versions.
1. [What happens if you forget the adapter](#what-happens-if-you-forget-the-adapter)<br>
   The message VanillaBP writes while booting, and the case where Quarkus reports the gap instead.
1. [Adapters are not the only thing that plugs in](#adapters-are-not-the-only-thing-that-plugs-in)<br>
   What an extension is, where its configuration lives, and the one you can look at.
1. [What is documented in the adapter's wiki?](#what-is-documented-in-the-adapters-wiki)<br>
   Which parts of the documentation only the adapter can write, so you know where to look for what.

> No BPMS in the house yet? Then start with [choosing a BPMS](Choosing-a-BPMS), which compares what the adapters
> can tell VanillaBP and what each engine asks of your application. The list below is the short answer to
> "which ones are there".

## Available BPMS adapters

| BPMS | Adapter type | Characteristics | Documentation |
|---|---|---|---|
| [Camunda 7](https://camunda.com/) | `camunda7` | embedded engine; delivers tasks in its own transaction, progresses workflows after yours committed | [Wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki) · [Repository](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter) |
| [Camunda 8](https://camunda.com/platform/) | `camunda8` | remote cluster, eventually consistent | [Wiki](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki) · [Repository](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter) |
| [bpm-crafters Process-Engine-API](https://github.com/bpm-crafters/process-engine-api) | `process-engine-api` | BPMS-agnostic API, treated as remote BPMS | [Wiki](https://github.com/vanillabp/process-engine-api-adapter/wiki) · [Repository](https://github.com/vanillabp/process-engine-api-adapter) |

An up-to-date list is also published at [https://www.vanillabp.io](https://www.vanillabp.io).

A BPMS which is not in that table needs an adapter written for it, and the guide for that is
[`ADAPTER-AUTHORS.md`](https://github.com/vanillabp/adapter-platform-integration/blob/main/migration-adapter/ADAPTER-AUTHORS.md):
the two interfaces an adapter implements, what the VanillaBP core does on its behalf so that no adapter builds it
twice, and the promises an adapter's answers make. It is written for the team building an adapter, not for an
application using one.

## The dependency to add

| BPMS | Spring Boot artifact | Quarkus extension |
|---|---|---|
| Camunda 7 | `org.camunda.community.vanillabp:camunda7-adapter-spring-boot` | `org.camunda.community.vanillabp:camunda7-adapter-quarkus` |
| Camunda 8 | `org.camunda.community.vanillabp:camunda8-adapter-spring-boot` | `org.camunda.community.vanillabp:camunda8-adapter-quarkus` |
| Process-Engine-API | `io.vanillabp:process-engine-api-adapter-spring-boot` | `io.vanillabp:process-engine-api-adapter-quarkus` |

Give the dependency a version of its own: adapters are released on their own schedule, so the
VanillaBP BOM deliberately does not manage their versions. On Spring Boot the adapter also brings
VanillaBP's Spring Boot integration along, so that is the only VanillaBP dependency your
application needs besides the workflow module.

Several adapters at the same time are allowed and are what [BPMS migration](BPMS-migration) is
built on.

## What happens if you forget the adapter

Nothing runs, and VanillaBP says so while the application boots:

```
No VanillaBP BPMS adapter found in classpath! A workflow module was found (a 'META-INF/workflow-module'
marker file), but no adapter which could run its workflows - and on Spring Boot an adapter is also what
brings VanillaBP's Spring Boot integration, which is missing as well.

Add a BPMS adapter as a dependency of your application. Which adapters exist, and the Maven coordinates
of each one, is listed at
  https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-adapters
Adding several adapters is what migrating from one BPMS to another needs - VanillaBP runs them side by
side.
Their versions are NOT managed by the VanillaBP BOM: BPMS adapters are released on their own schedule,
so name a version of your own.
```

On Quarkus the same message asks for an adapter extension and points at the table above for its name.
An application which brings no workflow module at all is not reported - it has nothing to run.

That message comes from the core extension `vanillabp-quarkus-integration`, so it needs that extension
to be part of the module which builds the application. Where it is missing too, no VanillaBP code takes
part in the build and Quarkus reports the gap in its own words, as an unsatisfied dependency for type
`io.vanillabp.spi.process.ProcessService`. The
[Quarkus integration](Quarkus-integration#if-the-extension-is-missing-quarkus-reports-it-not-vanillabp)
page shows that error and which dependencies belong where.

## Adapters are not the only thing that plugs in

Besides the BPMS adapter, an *extension* may take part in deploying your workflow modules. It joins the
deployment after the adapter has read and deployed a model, sees that same model, wires its own concerns
against it and starts and stops alongside the adapter. What it never does is talk to the BPMS on
VanillaBP's behalf; that stays the adapter's job.

An extension may bring annotations of its own. Your workflow service then carries methods VanillaBP
itself knows nothing about, found by the same scan which finds your `@WorkflowTask` methods, and what
such a method means is described by the extension rather than by this wiki. Where an extension reports
something to a system outside your application, it writes that report into the
[phase-two outbox](Spring-Boot-integration#configure-the-transaction-outbox) your application already
has. The report is therefore sent once your transaction committed and repeated until it arrives, and a
receiver which is down costs a delay rather than the report.

Configuration lives in the places the VanillaBP core reserves for an extension, and those places are
[the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at). An extension
reads both halves of that ladder: the four levels a setting which is not about a BPMS knows, and the four
which name one adapter, because an application may run two adapters and has to be able to tell them
different things. That makes eight positions. `vanillabp.extensions.<extension>.*` is the most general
one and
`vanillabp.workflow-modules.<module>.workflows.<workflow>.tasks.<task>.adapters.<adapter>.extensions.<extension>.*`
the most specific, and they merge key by key like every other setting.

Reading both halves needs one rule the ladder does not: which of the two wins where both say something.
The level is asked first, and inside a level the adapter beats what that level says in general. So what a
workflow says for all adapters beats what the workflow module told one of them, and what the workflow
told that one adapter beats what the workflow itself says. What an adapter is told never reaches the
other one.

Which keys stand below an extension is the extension's own documentation. An extension which brings no
configuration of its own from earlier days has nothing to do for any of this: VanillaBP binds
`vanillabp.extensions.<extension>` itself, as flat text, hands that section over as it was written and
declares nothing inside it.

An extension may bring a section of the tree of its own instead, and one does: the Business Cockpit reads
`vanillabp.cockpit.*` and the `cockpit` sections of a workflow module, which are the places its version 1
read, so an application upgrading to version 2 keeps its configuration. Such an extension binds that part
of the tree itself, with the same overlay a BPMS adapter uses for keys of its own: a
`@ConfigurationProperties("vanillabp")` class on Spring Boot, a second `@ConfigMapping(prefix = "vanillabp")`
on Quarkus. VanillaBP neither reads those keys nor knows them, and on Quarkus the overlay is what keeps a
key below `vanillabp` from ending the startup.

The [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit) is the extension to look
at if you want a concrete one. It reports the user tasks and the workflows of your modules to a cockpit
server where users then work on their tasks, and your application says what the cockpit shows about each
of them by writing details providers. Its platform-neutral half `extensions-commons` lives in the
cockpit's own repository and knows no BPMS. The half which knows one comes in a repository per BPMS, and
its wiki carries the dependency, the keys and what that engine is able to tell the cockpit:
[Camunda 7](https://github.com/vanillabp/businesscockpit-camunda7-adapter),
[Camunda 8](https://github.com/vanillabp/businesscockpit-camunda8-adapter) and the
[Process-Engine-API](https://github.com/vanillabp/businesscockpit-process-engine-api-adapter).
Coming from version 1, [Business Cockpit](Migrating-from-version-1#6-business-cockpit) on the migration
page says what an upgrade changes.

As a user of an extension you only add its dependency and configure it as its own documentation
describes. Building one is a different matter: the mechanism (`ExtensionWiringService`, ordering, model
matching) is documented for contributors in
[`migration-adapter/README.md`](https://github.com/vanillabp/adapter-platform-integration/blob/main/migration-adapter/README.md).
That module is the part of VanillaBP which knows about all configured adapters and elects between them, see the
[glossary](Home#glossary); nothing about it is configured by an application.

## What is documented in the adapter's wiki?

Three things, each of which only that adapter can tell you. Everything else, the behavior which is
identical on every BPMS, is described here in this wiki and not repeated per adapter.

Its *Configuration* page carries the dependencies to add, the minimal configuration and the adapter's
own keys below `vanillabp.adapters.<id>.*` (and, where a key varies by scope, below workflow module,
workflow and task, see [Configure the adapters](Spring-Boot-integration#configure-the-adapters)). It
also says what your BPMN model has to look like for that BPMS: which attribute names a task definition,
what a message event needs, and what of the workflow aggregate reaches the BPMS.

Its *What becomes of a shared value* page answers what that BPMS does to the values your aggregate
shares once VanillaBP has flattened them: which of them it stores as itself, what the rest needs, how
your application influences that and what it costs to say nothing. Every adapter wiki asks those four
questions in the same order, so two BPMS can be read side by side.

Its *Deviations* page lists where that adapter does not deliver what this wiki promises, one sentence
each, with an outlook where there is one. The reasoning behind a deviation lives in the adapter
repository's `README.md`, which the entry links.
