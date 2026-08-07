## Before you start with VanillaBP

VanillaBP applies hexagonal architecture to business process applications.  
**It decouples your application from the underlying BPMS, protecting your business logic from external dependencies.**

It helps achieve this by introducing a small set of concepts that simplify your business application.  
To get the most out of VanillaBP, you should be familiar with the following concepts:

1. **Process versus Workflow:**<br>
   In VanillaBP, the term *“process”* refers to the BPMN model itself (e.g. *customer onboarding*), while *“workflow”* refers to a concrete execution of that process (e.g. *onboarding customer “John Doe”*).

1. **SPI for Java:**<br>
   This is the Java API consisting of interfaces, annotations, and enums (SPI = [Service Provider Interface](https://en.wikipedia.org/wiki/Service_provider_interface)). This is about how you use VanillaBP in your business applications. [Learn more...](https://github.com/vanillabp/spi-for-java)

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
   A workflow module is encapsulated and distinct from other workflow modules. It provides a dedicated scope to avoid name clashes (e.g. BPMN process IDs or event names), even if the underlying BPMS does not support scoping out of the box (e.g. multi-tenancy). [Learn more...](Workflow-modules)

1. **Workflow aggregates:**<br>
   VanillaBP encourages the use of an [aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html) specific to each process to store workflow-specific data. This aggregate is persisted in a storage of your choice. Depending on the platform you are using, default implementations are available. [Learn more...](Workflow-aggregates)

1. **Workflow tasks:**<br>
   Methods annotated with `@WorkflowTask` process the BPMN's tasks. VanillaBP loads the workflow aggregate, runs the method within a transaction and saves the aggregate - including a uniform error/retry contract across all BPMS. [Learn more...](Workflow-tasks)

1. **Viewing workflows:**<br>
   The BPMN diagram of a workflow and its execution history are available through the same API for every BPMS - everything a BPMN viewer needs to show users where a workflow stands. [Learn more...](Viewing-workflows)

1. **BPMS migration:**<br>
   Several BPMS can be configured side by side, ordered by priority: new workflows start in the first-priority BPMS while operations on existing workflows are routed to the BPMS holding them. Migrating to another BPMS (on-prem to SaaS, version upgrades, vendor switch) is therefore just a configuration change. [Learn more...](BPMS-migration)

1. **Extensions:**<br>
   Besides the BPMS adapter, other integrations may take part in deploying your workflow modules: they see the same BPMN models, may wire their own annotations against them and start and stop alongside the adapter (the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit) is the reference case). [Learn more...](Extensions)

## Coming from VanillaBP 1?

Your business code stays as it is — that is the promise of the SPI. What changes are dependencies, configuration and a few behaviors: [Migrating from VanillaBP 1 to 2](Migrating-from-version-1).
