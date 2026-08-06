## Available BPMS adapters

A *BPMS adapter* connects VanillaBP to a concrete business process management system. Your business code never
depends on it: you add the adapter as a dependency, configure it below `vanillabp.adapters.<id>` and reference it
in `vanillabp.prioritized-adapters` — everything else stays identical across all BPMS. Several adapters may be
active at the same time, which is the basis of [BPMS migration](BPMS-migration).

| BPMS | Adapter type | Characteristics | Documentation |
|---|---|---|---|
| [Camunda 7](https://camunda.com/) | `camunda7` | embedded engine, runs in the application's transaction | [Wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki) · [Repository](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter) |
| [Camunda 8](https://camunda.com/platform/) | `camunda8` | remote cluster, eventually consistent | [Wiki](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki) · [Repository](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter) |
| [bpm-crafters Process-Engine-API](https://github.com/bpm-crafters/process-engine-api) | `process-engine-api` | BPMS-agnostic API, treated as remote BPMS | [Wiki](https://github.com/vanillabp/process-engine-api-adapter/wiki) · [Repository](https://github.com/vanillabp/process-engine-api-adapter) |

An up-to-date list is also published at [https://www.vanillabp.io](https://www.vanillabp.io).

### What is documented in the adapter's wiki?

Everything which is specific to that BPMS — this wiki covers only what is identical everywhere:

1. **Getting started:** the dependencies to add and the minimal configuration.
1. **Configuration:** the adapter's own keys below `vanillabp.adapters.<id>.*` (and, where a key varies by scope,
   below workflow module, workflow and task — see [Configure the adapters](Spring-Boot-integration#configure-the-adapters)).
1. **[Workflow tasks](Workflow-tasks):** how a BPMN task is wired to a `@WorkflowTask` method in the model, how
   tasks are delivered and how the BPMS retries them.
1. **[Message correlation](Message-correlation):** which technical correlation mechanism is used and what has to be
   modelled for it.
1. **[Viewing workflows](Viewing-workflows):** which process definitions, BPMN XML and execution history the BPMS
   can serve, and what it needs for it.
1. **Transactional behavior and limitations:** whether the BPMS joins your transaction or needs VanillaBP's
   two-phase start, and which features the BPMS cannot provide.
