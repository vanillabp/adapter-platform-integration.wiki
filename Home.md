VanillaBP applies hexagonal architecture to business process applications. Your business code is
written against one small Java API and never against the API of a workflow engine, which is what
keeps your business logic free of the engine underneath and lets you exchange that engine later.

If you want to start coding right away: pick the page of your platform
([Spring Boot](Spring-Boot-integration) or [Quarkus](Quarkus-integration)), add the
[adapter](BPMS-adapters) of your BPMS and follow it top to bottom. The chapters below explain what
you did there and what else VanillaBP offers.

1. [To read before you start coding with VanillaBP](#to-read-before-you-start-coding-with-vanillabp)<br>
   The concepts this wiki uses, each with the page which explains it. Ten minutes of reading which
   save you the "what is all this for?" later on.
1. [Coming from VanillaBP 1?](#coming-from-vanillabp-1)<br>
   What an application on version 1 has to change, and what it may leave alone.
1. [Why a rule is what it is](#why-a-rule-is-what-it-is)<br>
   Where the reasoning behind a rule is written down, and why it stays readable.
1. [Glossary](#glossary)<br>
   The words this wiki uses for the concepts above, in the sense it uses them.

[![How the pieces fit together](https://raw.githubusercontent.com/vanillabp/adapter-platform-integration/main/diagrams/overview.png)](https://github.com/vanillabp/adapter-platform-integration/blob/main/diagrams/overview.excalidraw)

The picture shows the layers the rest of this wiki talks about: your application uses the SPI, a
platform integration brings the SPI to life, the VanillaBP core does the work which is the same on
every BPMS, and one adapter per BPMS talks to the engine. Your database holds the workflow
aggregate and the three tables VanillaBP owns; with Camunda 7 the engine's tables live there as well.

## To read before you start coding with VanillaBP

VanillaBP introduces a small set of concepts which simplify your business application. To get the
most out of it, you should be familiar with them.

1. **Process versus Workflow:**<br>
   In VanillaBP, *process* refers to the BPMN model itself (e.g. *customer onboarding*), while *workflow* refers to one concrete execution of that process (e.g. onboarding the customer *John Doe*).

1. **SPI for Java:**<br>
   The Java API of interfaces, annotations and enums (SPI = [Service Provider Interface](https://en.wikipedia.org/wiki/Service_provider_interface)). This is how you use VanillaBP in your business applications. [Learn more...](https://github.com/vanillabp/spi-for-java)

1. **Platform-specific integrations:**<br>
   Beyond the SPI, [platform integrations](Platform-integrations) provide implementations tailored to the platform you are running on.
   Currently supported platforms are:
   1. *Spring Boot* — [Learn more...](Spring-Boot-integration)
   1. *Quarkus* — [Learn more...](Quarkus-integration)

1. **BPMS adapters:**<br>
   For each BPMS a dedicated adapter connects VanillaBP to it. Adapters are interchangeable and may even be used side by side. Everything specific to a BPMS, the BPMN wiring conventions, the configuration keys and the transactional behavior, is documented in the adapter's own wiki. [Learn more...](BPMS-adapters)<br>
   No BPMS in the house yet? Then [choosing a BPMS](Choosing-a-BPMS) compares what the adapters can tell VanillaBP and what each engine asks of your application.
   1. *Camunda 7* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki)
   1. *Camunda 8* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki)
   1. *bpm-crafters Process-Engine-API* — [Learn more...](https://github.com/vanillabp/process-engine-api-adapter/wiki)

1. **Workflow modules:**<br>
   For each use case, the BPMN model and its implementation form a unit called a *workflow module*.
   It is encapsulated and distinct from every other workflow module, and it provides a dedicated scope which avoids name clashes (e.g. of BPMN process IDs or message names) even if the underlying BPMS has no scoping mechanism of its own (e.g. multi-tenancy). [Learn more...](Workflow-modules)

1. **Workflow aggregates:**<br>
   VanillaBP stores the data of a workflow in an [aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html) specific to its process. You persist that aggregate in a storage of your choice, and depending on the platform, ready-made implementations are available. [Learn more...](Workflow-aggregates)

1. **Starting workflows:**<br>
   Your application starts a workflow by handing VanillaBP the workflow aggregate. A workflow the BPMS starts on its own, by a timer, signal or conditional start event, gets its aggregate from a method of your workflow service, and that aggregate names the workflow. [Learn more...](Starting-workflows)

1. **Workflow tasks:**<br>
   Methods annotated with `@WorkflowTask` process the BPMN's tasks. VanillaBP loads the workflow aggregate, runs the method within a transaction and saves the aggregate, with the same error and retry contract on all BPMS. [Learn more...](Workflow-tasks)

1. **Timers:**<br>
   A BPMN timer makes a workflow wait, and the engine does the waiting. Which three forms a timer takes, how a deadline gets out of your workflow aggregate into the model, and how exact the firing is. [Learn more...](Timers)

1. **Event subprocesses:**<br>
   A part of a process which no sequence flow leads into. The interrupting form ends what it interrupts and is reported as a completed workflow, the non-interrupting one runs beside the rest and writes your aggregate a second time. [Learn more...](Event-subprocesses)

1. **Compensation:**<br>
   Undoing something the workflow already did. The model says when it happens, the handler is a `@WorkflowTask` like any other, and the order the handlers run in is the engine's answer rather than ours. [Learn more...](Compensation)

1. **Viewing workflows:**<br>
   The BPMN diagram of a workflow and its execution history are available through the same API for every BPMS: everything a BPMN viewer needs to show users where a workflow stands. [Learn more...](Viewing-workflows)

1. **Observability:**<br>
   Every task delivery is counted and measured, the BPMS adapters report what they know about their BPMS to your health endpoint, and every log line your handler writes names the workflow it belongs to. [Learn more...](Observability)

1. **More than one node:**<br>
   Several application instances need no configuration and no leader, and a shared election cache is a decision rather than a requirement. What each node knows, what an empty cache costs and the one case where it costs more than time stand in one place. [Learn more...](Running-more-than-one-node)

1. **BPMS migration:**<br>
   Several BPMS can be configured side by side, ordered by priority: new workflows start in the first-priority BPMS while operations on existing workflows are routed to the BPMS holding them. Migrating to another BPMS is therefore a configuration change, whether you move on-prem to SaaS, upgrade the engine or switch the vendor. [Learn more...](BPMS-migration)

1. **What VanillaBP is sized for:**<br>
   The kind of business process VanillaBP was built for, and the kind it was deliberately not built for. Worth reading before you decide, rather than in the middle of the introduction. [Learn more...](What-VanillaBP-is-sized-for)

1. **Extensions:**<br>
   An extension deploys alongside the adapter of your BPMS and brings annotations of its own, which you write on methods of your workflow service. Which of your methods an event of it reaches, what the start says about them and what such a method may do to your workflow aggregate. [Learn more...](Extensions)

1. **Integration SPI:**<br>
   VanillaBP answers a handful of questions itself, where an aggregate is stored above all. Where its answer does not fit your application, the integration SPI is the interface to replace it with your own, and an application on a supported persistence never needs it. [Learn more...](Integration-SPI)

## Coming from VanillaBP 1?

Your business code stays as it is, which is the promise of the SPI. What changes are dependencies, configuration and a few behaviors: [Migrating from VanillaBP 1 to 2](Migrating-from-version-1).

## Why a rule is what it is

Some rules on these pages carry a **(why)** link. It points at the numbered entry of a decision log which decided
that rule, in the repository owning it: the
[SPI](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md), the
[platform](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md) or the adapter
([Camunda 7](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/blob/main/DECISIONS.md),
[Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md),
[Process-Engine-API](https://github.com/vanillabp/process-engine-api-adapter/blob/main/DECISIONS.md)). An entry says
what was decided, why, and what was rejected on the way, so it answers the question a rule leaves open. Numbers are
handed out once and never reused, and an overturned decision keeps its entry and names its successor, so a link
stays valid.

## Glossary

The words this wiki uses for the concepts above, in the sense it uses them. Where a term has a page of its own,
that page is the long answer.

| Term | What it means here |
|---|---|
| **process** | the BPMN model, for instance *customer onboarding* |
| **workflow** | one execution of that model, for instance onboarding *John Doe*. The two words are never swapped |
| **[workflow module](Workflow-modules)** | one BPMN model or several, plus the code implementing them, for one use case, packaged as its own artifact. Its id comes from the marker file `META-INF/workflow-module`, and it is the scope which keeps identifiers apart from those of other modules |
| **[workflow aggregate](Workflow-aggregates)** | the entity holding the data of one workflow, persisted by your application. Its ID addresses the workflow from the start onwards |
| **shared values** | the part of the aggregate the BPMS gets to see, decided by `@SyncWithBPMS` and `@NoSyncWithBPMS`. BPMN expressions read those, never the aggregate itself |
| **[BPMS adapter](BPMS-adapters)** | the component connecting VanillaBP to one concrete BPMS. Your business code never depends on it. Writing one for a BPMS which has none yet is described in [`ADAPTER-AUTHORS.md`](https://github.com/vanillabp/adapter-platform-integration/blob/main/migration-adapter/ADAPTER-AUTHORS.md), the guide for adapter authors |
| **adapter id** | the name of one BPMS instance in your configuration, below `vanillabp.adapters.<id>`. It is persisted with everything belonging to that BPMS, which is why it is [never renamed](BPMS-migration#naming-adapter-ids-and-never-renaming-them) |
| **[BPMS election](BPMS-migration#election-guarantees)** | asking the configured adapters, in priority order, which of them holds a workflow. New workflows always start in the first-priority adapter; every other operation is routed to the BPMS holding the workflow |
| **[cluster](Running-more-than-one-node)** | several instances of your application against one database and one BPMS. Nothing has to be configured for it; what changes is what each instance knows |
| **[election cache](BPMS-migration#the-election-cache)** | what VanillaBP remembers about a successful election. A hint, never an answer: losing one costs a round of asking, never correctness |
| **migration adapter** | the part of VanillaBP which knows about all configured adapters and elects between them. You never configure it, and it is why several BPMS can run side by side |
| **two-phase start** | an operation is planned in your transaction and carried out after your commit. Phase one is your transaction, phase two is the moment after its commit, so the names say when work runs and not who runs it. What runs before the commit only asks, so a guiding error still arrives where you made the call |
| **[phase-two outbox](Spring-Boot-integration#configure-the-transaction-outbox)** | the store carrying whatever was planned for that moment across the commit, and across a crash: a call to a BPMS as much as an operation an extension planned for itself. It dispatches at least once, which is why an operation has to be repeatable |
| **[delivery log](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)** | the record VanillaBP writes for every task delivery it processed, so a repeated delivery is answered from it instead of running your handler again |
| **[extension](Extensions)** | something which takes part in deploying your workflow modules besides the adapter, for instance the [Business Cockpit](https://github.com/vanillabp/business-cockpit). You add its dependency and configure it as its own documentation says. Extension is what the VanillaBP core calls it; its own documentation calls it an adapter, one sitting next to the BPMS adapter which runs your workflows. The same thing seen from two sides |
| **[integration SPI](Integration-SPI)** | the interfaces an application implements to replace what VanillaBP answers by default, aggregate persistence above all, `io.vanillabp:vanillabp-integration-spi`. Rarely needed; the SPI for Java is the API your code calls instead |
| **platform integration** | the layer bringing VanillaBP to Spring Boot respectively Quarkus. The adapter for your BPMS brings it along on Spring Boot; on Quarkus it is an extension of its own |
