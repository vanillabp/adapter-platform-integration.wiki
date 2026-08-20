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
   For each BPMS a dedicated adapter connects VanillaBP to it. Adapters are interchangeable and may even be used side by side. Everything specific to a BPMS — the BPMN wiring conventions, the configuration keys, the transactional behavior — is documented in the adapter's own wiki. [Learn more...](BPMS-adapters)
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

## Coming from VanillaBP 1?

Your business code stays as it is, which is the promise of the SPI. What changes are dependencies, configuration and a few behaviors: [Migrating from VanillaBP 1 to 2](Migrating-from-version-1).
