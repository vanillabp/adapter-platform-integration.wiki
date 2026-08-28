## Before you start with VanillaBP

VanillaBP applies hexagonal architecture to business process applications.  
**It decouples your application from the underlying BPMS, protecting your business logic from external dependencies.**

It introduces a small set of concepts which simplify your business application.  
To get the most out of VanillaBP, you should be familiar with them:

1. **Process versus Workflow:**<br>
   In VanillaBP, *process* refers to the BPMN model itself (e.g. *customer onboarding*), while *workflow* refers to one concrete execution of that process (e.g. onboarding the customer *John Doe*).

1. **SPI for Java:**<br>
   The Java API of interfaces, annotations and enums (SPI = [Service Provider Interface](https://en.wikipedia.org/wiki/Service_provider_interface)) — this is how you use VanillaBP in your business applications. [Learn more...](https://github.com/vanillabp/spi-for-java)

1. **Platform-specific integrations:**<br>
   Beyond the SPI, [platform integrations](Platform-integrations) provide implementations tailored to the platform you are running on.  
   Currently supported platforms are:
   1. *Spring Boot* — [Learn more...](Spring-Boot-integration)
   1. *Quarkus* — [Learn more...](Quarkus-integration)

1. **BPMS adapters:**<br>
   For each BPMS a dedicated adapter connects VanillaBP to it. Adapters are interchangeable and may even be used side by side. Everything specific to a BPMS — the BPMN wiring conventions, the configuration keys, the transactional behavior — is documented in the adapter's own wiki. [Learn more...](BPMS-adapters)<br>
   No BPMS in the house yet? Then [choosing a BPMS](Choosing-a-BPMS) compares what the adapters can tell VanillaBP and what each engine asks of your application.
   1. *Camunda 7* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki)
   1. *Camunda 8* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki)
   1. *bpm-crafters Process-Engine-API* — [Learn more...](https://github.com/vanillabp/process-engine-api-adapter/wiki)

1. **Workflow modules:**<br>
   For each use case, the BPMN model and its implementation form a unit called a *workflow module*.  
   It is encapsulated and distinct from every other workflow module, and it provides a dedicated scope which avoids name clashes (e.g. of BPMN process IDs or message names) even if the underlying BPMS has no scoping mechanism of its own (e.g. multi-tenancy). [Learn more...](Workflow-modules)

1. **Workflow aggregates:**<br>
   VanillaBP stores the data of a workflow in an [aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html) specific to its process. You persist that aggregate in a storage of your choice — depending on the platform, ready-made implementations are available. [Learn more...](Workflow-aggregates)

1. **Starting workflows:**<br>
   Your application starts a workflow by handing VanillaBP the workflow aggregate. A workflow the BPMS starts on its own - a timer, signal or conditional start event - gets its aggregate built by VanillaBP, and your code has a say only if it wants one. [Learn more...](Starting-workflows)

1. **Workflow tasks:**<br>
   Methods annotated with `@WorkflowTask` process the BPMN's tasks. VanillaBP loads the workflow aggregate, runs the method within a transaction and saves the aggregate, with the same error and retry contract on all BPMS. [Learn more...](Workflow-tasks)

1. **Viewing workflows:**<br>
   The BPMN diagram of a workflow and its execution history are available through the same API for every BPMS: everything a BPMN viewer needs to show users where a workflow stands. [Learn more...](Viewing-workflows)

1. **Observability:**<br>
   Every task delivery is counted and measured, the BPMS adapters report what they know about their BPMS to your health endpoint, and every log line your handler writes names the workflow it belongs to. [Learn more...](Observability)

1. **BPMS migration:**<br>
   Several BPMS can be configured side by side, ordered by priority: new workflows start in the first-priority BPMS while operations on existing workflows are routed to the BPMS holding them. Migrating to another BPMS is therefore a configuration change, whether you move on-prem to SaaS, upgrade the engine or switch the vendor. [Learn more...](BPMS-migration)

## What VanillaBP is sized for

Business processes whose steps are minutes and days apart: an application which implements
such a process in high quality, at a price a normal project can afford. That is the trade
behind several design decisions you will meet in this wiki, the most visible one being that
VanillaBP asks the BPMS which engine holds a workflow rather than keeping a register of its
own. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#25-a-workflow-is-located-by-asking-not-by-a-registry)

It is deliberately not built for a stream of thousands of workflow operations per second. An
application of that shape has to be optimised anyway, in places a framework cannot reach, and
a project which needs it usually has the budget to build what it needs. Where the cost of
asking shows up first is a cluster of application nodes, and the answer there is a
[shared election cache](BPMS-migration#the-election-cache) rather than a different framework:
one node writes the association when the workflow starts and every other node reads it.

## Coming from VanillaBP 1?

Your business code stays as it is, which is the promise of the SPI. What changes are dependencies, configuration and a few behaviors: [Migrating from VanillaBP 1 to 2](Migrating-from-version-1).

## Why a rule is what it is

Some rules on these pages carry a **(why)** link. It points at the numbered entry of a decision log which decided
that rule, in the repository owning it: the
[SPI](https://github.com/vanillabp/spi-for-java/blob/main/DECISIONS.md), the
[platform](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md) or the adapter
([Camunda 7](https://github.com/vanillabp/camunda7-adapter/blob/main/DECISIONS.md),
[Camunda 8](https://github.com/vanillabp/camunda8-adapter/blob/main/DECISIONS.md),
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
| **[BPMS adapter](BPMS-adapters)** | the component connecting VanillaBP to one concrete BPMS. Your business code never depends on it |
| **adapter id** | the name of one BPMS instance in your configuration, below `vanillabp.adapters.<id>`. It is persisted with everything belonging to that BPMS, which is why it is [never renamed](BPMS-migration#naming-adapter-ids-and-never-renaming-them) |
| **[BPMS election](BPMS-migration#election-guarantees)** | asking the configured adapters, in priority order, which of them holds a workflow. New workflows always start in the first-priority adapter; every other operation is routed to the BPMS holding the workflow |
| **[election cache](BPMS-migration#the-election-cache)** | what VanillaBP remembers about a successful election. A hint, never an answer: losing one costs a round of asking, never correctness |
| **migration adapter** | the part of VanillaBP which knows about all configured adapters and elects between them. You never configure it, and it is why several BPMS can run side by side |
| **two-phase start** | an operation is planned in your transaction and carried out after your commit. What runs before the commit only asks, so a guiding error still arrives where you made the call |
| **[phase-two outbox](Spring-Boot-integration#configure-the-transaction-outbox)** | the store carrying those plans across the commit, and across a crash. It dispatches at least once, which is why an operation has to be repeatable |
| **[delivery log](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)** | the record VanillaBP writes for every task delivery it processed, so a repeated delivery is answered from it instead of running your handler again |
| **extension** | something which takes part in deploying your workflow modules besides the adapter, for instance the [Business Cockpit](https://github.com/vanillabp/business-cockpit). You add its dependency and configure it as its own documentation says |
| **platform integration** | the layer bringing VanillaBP to Spring Boot respectively Quarkus. The adapter for your BPMS brings it along on Spring Boot; on Quarkus it is an extension of its own |
