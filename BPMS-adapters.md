## Available BPMS adapters

A *BPMS adapter* connects VanillaBP to a concrete business process management system. Your business code never
depends on it: you add the adapter as a dependency, configure it below `vanillabp.adapters.<id>` and reference it
in `vanillabp.prioritized-adapters`. Everything else stays identical across all BPMS. Several adapters may be
active at the same time, which is the basis of [BPMS migration](BPMS-migration).

| BPMS | Adapter type | Characteristics | Documentation |
|---|---|---|---|
| [Camunda 7](https://camunda.com/) | `camunda7` | embedded engine; delivers tasks in its own transaction, progresses workflows after yours committed | [Wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki) · [Repository](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter) |
| [Camunda 8](https://camunda.com/platform/) | `camunda8` | remote cluster, eventually consistent | [Wiki](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki) · [Repository](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter) |
| [bpm-crafters Process-Engine-API](https://github.com/bpm-crafters/process-engine-api) | `process-engine-api` | BPMS-agnostic API, treated as remote BPMS | [Wiki](https://github.com/vanillabp/process-engine-api-adapter/wiki) · [Repository](https://github.com/vanillabp/process-engine-api-adapter) |

An up-to-date list is also published at [https://www.vanillabp.io](https://www.vanillabp.io).

### What happens if you forget the adapter

Nothing runs, and VanillaBP says so while the application boots:

```
No VanillaBP BPMS adapter found in classpath! A workflow module was found (a 'META-INF/workflow-module'
marker file), but no adapter which could run its workflows - and on Spring Boot an adapter is also what
brings VanillaBP's Spring Boot integration, which is missing as well.

Add one of these dependencies to your application:
  org.camunda.community.vanillabp:camunda7-adapter-spring-boot (Camunda 7, engine embedded into the application)
  org.camunda.community.vanillabp:camunda8-adapter-spring-boot (Camunda 8, remote cluster)
  io.vanillabp:process-engine-api-adapter-spring-boot (BPM-Crafters Process-Engine-API)
Adding several of them is what migrating from one BPMS to another needs - VanillaBP runs them side by side.
Their versions are NOT managed by the VanillaBP BOM: BPMS adapters are released on their own schedule, so
name a version of your own.
```

On Quarkus the same message names the adapter extensions (`camunda7-adapter-quarkus` and its siblings)
instead of the Spring Boot artifacts. An application which brings no workflow module at all is not
reported - it has nothing to run.

### Adapters are not the only thing that plugs in

Besides the BPMS adapter, an **extension** may take part in deploying your workflow modules: it sees the same BPMN
models the adapter sees, may wire its own annotations against them and starts and stops alongside the adapter. The
[VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit) is the reference case: it needs to know
which workflows and user tasks exist to show them.

As a user of an extension you only add its dependency and configure it as its own documentation describes. Building
one is a different matter: the mechanism (`ExtensionWiringService`, ordering, model matching) is documented for
contributors in
[`migration-adapter/README.md`](https://github.com/vanillabp/adapter-platform-integration/blob/main/migration-adapter/README.md).

### What is documented in the adapter's wiki?

Two things, both of which only that adapter can tell you. Everything else, the behavior which is identical on every
BPMS, is described here in this wiki and not repeated per adapter.

1. **Configuration:** the dependencies to add, the minimal configuration, the adapter's own keys below
   `vanillabp.adapters.<id>.*` (and, where a key varies by scope, below workflow module, workflow and task, see
   [Configure the adapters](Spring-Boot-integration#configure-the-adapters)), plus what your BPMN model has to look
   like for that BPMS: which attribute names a task definition, what a message event needs, and what of the
   workflow aggregate reaches the BPMS.
1. **Deviations:** where that adapter does not deliver what this wiki promises, one sentence each, with an outlook
   where there is one. The reasoning behind a deviation lives in the adapter repository's `README.md`, which the
   entry links.
