## What is a workflow module?

For each use case, the BPMN model and its implementation form a unit called a *workflow module*. A simple application consists of a single workflow module. Typically, an application has several, each representing a distinct use case.  

Take a taxi ride: the ride itself is the main workflow, while changing the pickup time or canceling the ride are secondary ones.  

In hexagonal architecture, use cases interact through interfaces — if they interact at all. Which parts of your application form independent workflow modules is therefore your decision.  
*Rule of thumb: if different teams could implement two use cases independently, they belong to separate workflow modules.*

A workflow module bundles everything it needs to run in its environment (e.g. a Spring Boot container or a Jakarta EE application server) — configuration and dependencies alike — as if it were a standalone application. Each workflow module should therefore be an independent Maven or Gradle module (JAR) carrying its own classes and resources (e.g. BPMN files).

*Hint:* Encapsulation at the workflow-module level does **not** imply separation at runtime. Runtime isolation depends on the platform.

---

## What is a workflow module good for?

1. **Encapsulation:**  
   A workflow module never interacts with another one directly, only through well-defined APIs. The concept makes that boundary explicit and forces you to think about where one use case ends and the next one begins. Changes to one use case are then less likely to break another — a core goal of hexagonal architecture.

1. **Avoiding name clashes:**  
   When several teams build several processes, BPMN identifiers (process IDs, message names, etc.) collide sooner or later. Traditionally, that calls for coordination between teams. Workflow modules remove the need: identifiers are mapped to a dedicated scope of visibility (e.g. multi-tenancy) or transparently prefixed.

1. **Scopes of visibility:**  
   Some BPMS support scopes of visibility, and each workflow module maps to its own. Operators then see only the workflows they are responsible for, which simplifies their daily business.

1. **Runtime separation:**  
   A workflow module may be isolated at runtime by a dedicated classloader. Whether that is possible depends on the platform VanillaBP runs on: currently none of them does it, but this may change.

---

## Do I need to define a workflow module?

Yes. Communication with the underlying BPMS needs one. At a minimum, your entire business process application forms a single workflow module. Other systems know the same idea for similar reasons — Kafka's consumer group IDs, for example.

If your application covers several business use cases, splitting them into separate workflow modules is your decision. For readability and maintainability you should introduce modules with clearly defined boundaries (internal APIs and the like) anyway — and wherever that matches your mental model, mark them as workflow modules.

---

## Building a workflow module

### Maven / Gradle

Each workflow module is an independent Maven or Gradle module (JAR). If it represents a single use case rather than the entire application (e.g. in a multi-module setup), follow these rules:

1. Only add dependencies required to satisfy the compiler. Runtime dependencies must be provided by the main application module.
1. Runtime dependencies used exclusively for tests must have scope `test`.
1. The workflow module should be an encapsulated bundle containing:
   1. Classes implementing the use case.
   1. BPMS resources (BPMN files, etc.) driving or driven by those classes (see [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)).
   1. Configuration files required only by the workflow module (see [Configuration](#configuration)).

---

### Publishing a workflow module

A module which is consumed by an application it does not know has to make itself usable without that application knowing anything about it. What that takes is platform-specific and answered on both platform pages: [Spring Boot](Workflow-modules-in-Spring-Boot#publishing-a-workflow-module-it-brings-its-own-wiring) and [Quarkus](Workflow-modules-in-Quarkus#publishing-a-workflow-module).

---

### Workflow module ID

Each workflow module has its own ID. This identifier is used to define scopes of visibility and to avoid name clashes. Choose an ID that clearly names the use case implemented by the module.

The ID is visible to people in some contexts (e.g. to operators). It should therefore not only identify the module uniquely but also convey its purpose without further context. Where abbreviations are unavoidable, combine them with a prefix well known in your organization, so that people unfamiliar with the abbreviation can still find the documentation behind it.

Examples for the use case *loan approval* in the *online banking* department:

1. *loan-approval* — self-explanatory ID  
1. *onlinebanking-loan-approval* — self-explanatory ID with context prefix  
1. *onlinebanking-la* — context prefix with shortcut `la`, which must be well known within the online banking team  
1. *ob-la* — shortcuts `ob` (online banking) and `la` (loan approval), both of which must be well known within the organization  

The ID must not contain characters any of the involved systems rejects — stick to alphanumeric characters, hyphens and underscores. The systems involved are:

1. *File system:* The ID may be used as a directory name.
1. *BPMS tenant ID:* The ID may be used as a tenant identifier in the BPMS.
1. *BPMN element IDs:* If the BPMS does not support multi-tenancy, the ID may be used as a prefix for BPMN element IDs (process IDs, message IDs, etc.) to avoid name clashes.

---

## How name clashes are avoided

Two workflow modules may legitimately use the same BPMN process id, message name or task definition, so something has
to scope them apart. Which mechanism is used is **configured per adapter** and resolvable per workflow module and workflow [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#9-identifiers-are-scoped-at-the-bpms-boundary-and-nowhere-else):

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
| `by-adapter` | the BPMS' own isolation is used. Camunda 7 and Camunda 8 deploy a workflow module under a *tenant* named after the module (the name can be overridden with the adapter's `tenant-id`). A BPMS without such a mechanism rejects this mode at startup and names the alternatives. |
| `use-prefix` | VanillaBP **prefixes the identifiers** with the workflow module id before they reach the BPMS and strips the prefix off again on the way back. No tenant is involved, which is the point: BPMS vendors license per tenant. |
| `none` | nothing is scoped: you guarantee that your identifiers are unique across all of your workflow modules. |

### What applies if you configure nothing

`by-adapter`, on every adapter. That is what VanillaBP 1 deployed: a tenant named after the workflow module, on
Camunda 7 as well as on Camunda 8. An application upgrading from version 1 without touching its configuration
therefore keeps addressing the workflows it started back then, which is the whole reason the default is not a matter
of taste. What differs is what each BPMS asks for in return:

| Adapter | What `by-adapter` deploys | What the BPMS needs for it |
|---|---|---|
| Camunda 7 | a tenant named after the workflow module | nothing. A tenant id is an attribute of the deployment, so the engine accepts any name and creates nothing |
| Camunda 8 | a tenant named after the workflow module | multi-tenancy enabled AND the tenant present in the cluster. A cluster from the stock image has it switched off and rejects a tenant id, so the boot ends with a message naming `use-prefix` and `none` as the ways out |
| Process-Engine-API | nothing it could deploy | that BPMS has no isolation of its own, so the adapter refuses the mode and the boot ends until you choose `use-prefix` or `none` |

Choosing `none` protects nothing, so each adapter reports it at startup with a WARN per workflow module naming the
options its BPMS offers instead. If your identifiers really are unique across all workflow modules, `none` is a valid
answer - say so once with the adapter's `accept-unscoped-identifiers: true` and the warning is gone. That property is
an acknowledgement, not a log-level setting: the decision stays visible in the configuration instead of being drowned
in a log filter.

### A configured tenant which no mode uses

`vanillabp.adapters.<id>.tenant-id` only names the tenant of `by-adapter`. Configuring one while the mode resolves to
`none` or `use-prefix` everywhere is a contradiction: the deployment would use no tenant at all and silently ignore
the name. The boot **fails** then, naming both ways out - remove the tenant property, or set the mode to `by-adapter`
(adapter-wide or for a single workflow module, which is enough to put the tenant to use).

### And what the BPMS says about the tenant

Where `by-adapter` applies, the adapter asks the BPMS about the tenant before deploying:

- **Camunda 8** looks the tenant up in the cluster. A cluster with multi-tenancy switched off, or one which does not
  know the tenant, fails the boot with a message naming the property to change instead of the engine's raw rejection.
  Anything that is not an answer of the cluster (an unreachable cluster, a timeout) is left to the deployment.
- **Camunda 7** needs no tenant to exist: a tenant id is an attribute of the deployment, so the engine accepts any
  name and creates nothing. Registered tenants (`ACT_ID_TENANT`) matter for tenant memberships and authorization
  only, so the adapter merely WARNs if the identity service knows tenants but not this one.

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
not end up under the same prefixed identifier. Both fail the boot naming what to rename. Not every identifier needs
prefixing on every BPMS either: each [adapter's wiki](BPMS-adapters) documents what it rewrites and why (Camunda 7,
for example, leaves task definitions alone because they are process-local there).

### Changing the mode later is a BPMS migration

Switching a running application from `by-adapter` to `use-prefix` is **not** a configuration change: the identifiers
the BPMS knows would change, and workflows started earlier would no longer be found. Use VanillaBP's
[BPMS migration](BPMS-migration#leaving-tenants-behind) instead: a second adapter id which differs only in this
setting.

## Where VanillaBP looks for BPMN files

The BPMN files of a workflow module are read from a *resources location*, which normally needs **no configuration**: it follows a convention derived from the classpath. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#8-what-a-convention-can-derive-is-not-configured-and-what-is-wrong-is-said-at-startup)

| Situation | BPMN location |
|---|---|
| several workflow modules, or a single one shipped as its own artifact | `classpath*:<workflow-module-id>/processes/<adapter-id>` |
| exactly one workflow module, declared by the application's MAIN artifact | `classpath*:<workflow-module-id>/processes/<adapter-id>`, and `classpath*:processes/<adapter-id>` if the first holds nothing |

The second row names two locations for one reason: a workflow module tested inside **its own** Maven module is the main artifact of that test, while its files sit where the packaged application needs them — below the module ID. Both are searched, the module's own location first, and the first one holding BPMN files wins, so a process is never deployed twice. It is the same rule the module's [configuration files](#configuration) follow.

The location is **adapter-specific** on purpose: BPMN models usually carry BPMS-specific attributes, and keeping one directory per adapter is what makes a later [BPMS migration](BPMS-migration) (both BPMS running side by side) possible without touching the files. The adapter ID directory carries the ID, not the type: during a migration `processes/camunda7` and `processes/camunda8` (or `processes/old-bpms` and `processes/new-bpms`) sit next to each other.

Deviating from the convention is a matter of one property, resolved in this order:

1. `vanillabp.workflow-modules.<module>.adapters.<id>.resources-location` — an explicit location for that module and adapter (BPMS-specific BPMN),
1. `vanillabp.resources-location` — one location for BPMN which is **not** specific to any BPMS,
1. the convention above.

If a location contains no BPMN file, booting is not aborted (the module may deliver its BPMN later): a warning names the locations which were searched and the property to override them. A workflow module **none** of its adapters found files for is reported as an error, because nothing of that module can run and the failure would otherwise arrive much later, from the BPMS, as an unknown process.

## Configuration

Application platforms such as Spring Boot or Quarkus keep their configuration in property files (e.g. `application.yaml`): some properties are shared across all environments, others are specific to one (local, development, production). A runtime *profile* selects the active configuration (e.g. `java -Dspring.profiles.active=prod`), and profile-specific files (e.g. `application-prod.yaml`) add to or override the common ones.

Since a workflow module is an encapsulated application for one use case, configuration used only by that module should stay inside it. Otherwise the configuration of a use case is scattered across Maven or Gradle modules and becomes hard to understand and maintain.

VanillaBP platform integrations extend the platform's configuration mechanism to load additional property files shipped with the workflow module. Such a file is named after the workflow module ID instead of `application`. Profiles work as usual. Examples:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Every property only the *loan approval* workflow module needs belongs in one of these files. Properties derived from a common one (e.g. a URL whose hostname differs per environment) are built by substitution:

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

A workflow module file carries **defaults**. Everything the application configures wins over it, whichever file the application uses. That is what makes the substitution above work in both directions: the module reads a value the application set, and the application overrides a value the module shipped. From strongest to weakest:

1. system properties
1. environment variables
1. the configuration of the application, wherever it lives (its classpath, a file next to the runner, an imported location)
1. `loan-approval-prod.yaml` / `loan-approval-prod.properties`
1. `loan-approval.yaml` / `loan-approval.properties`

Only the module's own profile-specific file beats its plain one. Both platforms answer this the same way; the exact ordering of the files *within* one of these groups is the platform's own and is written out per platform: [Spring Boot](Workflow-modules-in-Spring-Boot#priority), [Quarkus](Workflow-modules-in-Quarkus#priority).

*Hint:* Property loading mechanisms and conventions are platform-specific. Refer to the documentation linked in the [Platforms](#platforms) section for details.

### Platforms

Refer to the platform-specific documentation for details on how to define a workflow module:
1. [Spring Boot](Workflow-modules-in-Spring-Boot)
1. [Quarkus](Workflow-modules-in-Quarkus)
