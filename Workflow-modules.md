## What is a workflow module?

For each use case, the BPMN model and its implementation form a unit called a *workflow module*. A simple application may consist of only one workflow module. Typically, an application consists of multiple workflow modules, each representing a distinct use case.  

Examples include different workflows of a taxi ride, such as the main ride workflow and secondary workflows like changing the pickup time or canceling the ride.  

In terms of hexagonal architecture, each use case should interact with others through interfaces, if interaction is required at all. It is therefore up to you to decide which parts of your application form independent workflow modules.  
*Rule of thumb: If different teams could implement the use cases independently, they should be separate workflow modules.*

To encapsulate a workflow module in its runtime environment (e.g. a Spring Boot container or a Jakarta EE application server), all required configuration and dependencies are bundled as if it were a standalone application. For this reason, each workflow module should be an independent Maven or Gradle module (JAR) containing its own classes and resources (e.g. BPMN files).

*Hint:* Encapsulation at the workflow-module level does **not** imply separation at runtime. Runtime isolation depends on the platform.

---

## What is a workflow module good for?

1. **Encapsulation:**  
   A workflow module must not directly interact with other workflow modules. Instead, interaction happens via well-defined APIs. The workflow-module concept makes this separation explicit and forces you to think about clear boundaries between use cases. This improves application stability, since changes to one use case are less likely to affect others. This is a core goal of hexagonal architecture.

1. **Avoiding name clashes:**  
   When multiple teams develop multiple processes, BPMN object names (process IDs, event names, etc.) may accidentally collide. Traditionally, this requires inter-team coordination. Workflow modules eliminate this by mapping names to a dedicated scope of visibility (e.g. via multi-tenancy) or by transparently prefixing them to avoid clashes.

1. **Scopes of visibility:**  
   Some BPMSs support scopes of visibility. Each workflow module can map to its own scope. For DevOps teams, this allows users to see only the workflows they are responsible for, which simplifies operations.

1. **Runtime separation:**  
   A workflow module may be isolated at runtime using a dedicated classloader. Whether this is possible depends on the platform used with VanillaBP. Currently, no platform supports this, but it may be introduced in the future.

---

## Do I need to define a workflow module?

Yes. A workflow module is required for communication with the underlying BPMS. At a minimum, your entire business process application forms a single workflow module. This concept exists in other systems for similar reasons (e.g. Kafka uses consumer group IDs for coordination).

If your application covers multiple business use cases, it is up to you whether to split them into separate workflow modules. However, for readability and maintainability, you should strongly consider introducing modules with clearly defined boundaries (internal APIs, etc.). If this aligns with your mental model, you can mark those modules as workflow modules.

---

## Building a workflow module

### Maven / Gradle

Each workflow module is an independent Maven or Gradle module (JAR). If the module represents only a single use case rather than the entire application (e.g. in a multi-module setup), the following rules should be followed:

1. Only add dependencies required to satisfy the compiler. Runtime dependencies must be provided by the main application module.
1. Runtime dependencies used exclusively for tests must have scope `test`.
1. The workflow module should be an encapsulated bundle containing:
   1. Classes implementing the use case.
   1. BPMS resources (BPMN files, etc.) driving or driven by those classes (see [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)).
   1. Configuration files required only by the workflow module (see [Configuration](#configuration)).

---

### Workflow module ID

Each workflow module has its own ID. This identifier is used to define scopes of visibility and to avoid name clashes. Choose an ID that clearly names the use case implemented by the module.

The workflow module ID is visible to users in certain contexts (e.g. DevOps teams). Therefore, it should not only uniquely identify the module but also convey its purpose without requiring additional context. Abbreviations are sometimes unavoidable; in that case, use a well-known prefix that provides sufficient context. This helps people unfamiliar with the abbreviation find the relevant documentation within your organization.

Examples for the use case *loan approval* in the *online banking* department:

1. *loan-approval* — self-explanatory ID  
1. *onlinebanking-loan-approval* — self-explanatory ID with context prefix  
1. *onlinebanking-la* — context prefix with shortcut `la`, which must be well known within the online banking team  
1. *ob-la* — shortcuts `ob` (online banking) and `la` (loan approval), both of which must be well known within the organization  

The workflow module ID must not contain characters that are unsupported by any involved system. Therefore, it is recommended to use only alphanumeric characters, hyphens, and underscores. Relevant systems include:

1. *File system:* The ID may be used as a directory name.
1. *BPMS tenant ID:* The ID may be used as a tenant identifier in the BPMS.
1. *BPMN element IDs:* If the BPMS does not support multi-tenancy, the ID may be used as a prefix for BPMN element IDs (process IDs, message IDs, etc.) to avoid name clashes.

---

## How name clashes are avoided

Two workflow modules may legitimately use the same BPMN process id, message name or task definition — something has to
scope them apart. Which mechanism is used is **configured per adapter** and resolvable per workflow module and workflow:

```yaml
vanillabp:
  adapters:
    camunda8:
      name-clash-avoidance: use-prefix     # adapter-wide default
  workflow-modules:
    loan-approval:
      adapters:
        camunda8:
          name-clash-avoidance: by-adapter # ... this module keeps its tenant
```

| Mode | What happens |
|---|---|
| `by-adapter` | **the default** — the BPMS' own isolation is used. Camunda 7 and Camunda 8 deploy a workflow module under a *tenant* named after the module (the name can be overridden with the adapter's `tenant-id`). A BPMS without such a mechanism rejects this mode at startup and names the alternatives. |
| `use-prefix` | VanillaBP **prefixes the identifiers** with the workflow module id before they reach the BPMS and strips the prefix off again on the way back. No tenant is involved — which is the point: BPMS vendors license per tenant. |
| `none` | nothing is scoped: you guarantee that your identifiers are unique across all of your workflow modules. |

### What prefixing does — and what it does not

Prefixing is **transparent**: your business code, your `ProcessService` calls, your BPMN files and your configuration
all keep the plain identifiers. Only the BPMS sees the prefixed ones. The separator is `__` (two underscores, legal in
a BPMN element id):

| Identifier | Deployed as |
|---|---|
| BPMN process id `RiskAssessment` | `loan-approval__RiskAssessment` |
| message name `PaymentReceived` | `loan-approval__PaymentReceived` |
| error code `PAYMENT_FAILED` | `loan-approval__PAYMENT_FAILED` |
| signal name / escalation code | prefixed likewise |
| task definition `scoreApplicant` | `loan-approval__RiskAssessment__scoreApplicant` |

A **task definition additionally carries its BPMN process**, because reusing one task implementation across processes
is an anti-pattern. If you do it deliberately, switch that part off with
`prefix-task-definitions-per-process: false` (the module part always stays).

Two guardrails protect you at startup: a workflow module id must not contain `__`, and two different processes must
not end up under the same prefixed identifier — both fail the boot naming what to rename. Note also that not every
identifier needs prefixing on every BPMS; each [adapter's wiki](BPMS-adapters) documents what it rewrites and why
(Camunda 7, for example, leaves task definitions alone because they are process-local there).

### Changing the mode later is a BPMS migration

Switching a running application from `by-adapter` to `use-prefix` is **not** a configuration change: the identifiers
the BPMS knows would change, and workflows started earlier would no longer be found. Use VanillaBP's
[BPMS migration](BPMS-migration#leaving-tenants-behind) instead — a second adapter id which differs only in this
setting.

## Where VanillaBP looks for BPMN files

The BPMN files of a workflow module are read from a *resources location*, which normally needs **no configuration**: it follows a convention derived from the classpath.

| Situation | BPMN location |
|---|---|
| several workflow modules, or a single one shipped as its own artifact | `classpath*:<workflow-module-id>/processes/<adapter-id>` |
| exactly one workflow module, declared by the application's MAIN artifact | `classpath*:processes/<adapter-id>` |

The location is **adapter-specific** on purpose: BPMN models usually carry BPMS-specific attributes, and keeping one directory per adapter is what makes a later [BPMS migration](BPMS-migration) (both BPMS running side by side) possible without touching the files. The adapter ID directory is the ID, not the type — during a migration `processes/camunda7` and `processes/camunda8` (or `processes/old-bpms` and `processes/new-bpms`) sit next to each other.

Deviating from the convention is a matter of one property, resolved in this order:

1. `vanillabp.workflow-modules.<module>.adapters.<id>.resources-location` — an explicit location for that module and adapter (BPMS-specific BPMN),
1. `vanillabp.resources-location` — one location for BPMN which is **not** specific to any BPMS,
1. the convention above.

If a location contains no BPMN file, booting is not aborted (the module may deliver its BPMN later): a warning names the location which was searched and the property to override it.

## Configuration

On common application platforms such as Spring Boot or Quarkus, application configuration is typically stored in property files (e.g. `application.yaml`). Usually, there are environment-specific properties (local, development, production) and properties shared across all environments. A runtime *profile* selects the active configuration (e.g. `java -Dspring.profiles.active=prod`), and profile-specific files (e.g. `application-prod.yaml`) add or override common properties.

Since a workflow module is effectively an encapsulated application for a specific use case, configuration used exclusively by that module should remain within the workflow module. Otherwise, configuration becomes scattered across multiple Maven or Gradle modules, making it harder to understand and maintain.

VanillaBP platform integrations extend the default configuration mechanism to load additional property files bundled with the workflow module. Instead of the `application` prefix, the workflow module ID is used as the file name. Profiles are supported as well. Examples:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

All properties required only by the *loan approval* workflow module should be placed in one of these files. If a property is derived from a common property (e.g. a URL where only the hostname differs between environments), property substitution can be used:

- `application-prod.yaml`:
  ```yaml
  external-systems:
    banking:
      hostname: prod.awesomebank.com
  ```
- `loan-approval-prod.yaml`:
  ```yaml
  loan-approval:
    banking:
      base-url: https://${external-systems.banking.hostname}/api/v1
  ```

*Hint:* Property loading mechanisms and conventions are platform-specific. Refer to the documentation linked in the [Platforms](#platforms) section for details.

### Platforms

Refer to the platform-specific documentation for details on how to define a workflow module:
1. [Spring Boot](Workflow-modules-in-Spring-Boot)
1. [Quarkus](Workflow-modules-in-Quarkus)
