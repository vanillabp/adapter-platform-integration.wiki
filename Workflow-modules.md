For each use case, the BPMN model and its implementation form a unit called a *workflow module*. A
simple application consists of a single workflow module; typically, an application has several, each
representing a distinct use case. If you only want to get going, the two [platform pages](#platforms)
at the bottom show what defining one looks like in a project; the rest of this page explains why the
concept exists and what it buys you.

1. [What is a workflow module?](#what-is-a-workflow-module)<br>
   What the unit is, and how to tell where one use case ends and the next one begins.
1. [What is a workflow module good for?](#what-is-a-workflow-module-good-for)<br>
   The four things the concept buys you, encapsulation and freedom from name clashes above all.
1. [Do I need to define a workflow module?](#do-i-need-to-define-a-workflow-module)<br>
   Yes, at least one. Whether you want more than one is your decision.
1. [Building a workflow module](#building-a-workflow-module)<br>
   The Maven or Gradle module, what belongs in it, publishing it, and choosing its ID.
1. [How name clashes are avoided](#how-name-clashes-are-avoided)<br>
   The three modes, what each BPMS asks for in return, and why changing the mode later is a migration.
1. [Where VanillaBP looks for BPMN files](#where-vanillabp-looks-for-bpmn-files)<br>
   The convention which normally needs no configuration, the one property which overrides it, and
   the decision tables which travel with the processes calling them.
1. [Configuration](#configuration)<br>
   The configuration files a module ships, what beats what, and the levels a single setting may be
   written at.
1. [Platforms](#platforms)<br>
   Where to continue for Spring Boot and for Quarkus.

## What is a workflow module?

Take a taxi ride: the ride itself is the main workflow, while changing the pickup time or canceling
the ride are secondary ones.

In hexagonal architecture, use cases interact through interfaces, if they interact at all. Which
parts of your application form independent workflow modules is therefore your decision. A rule of
thumb: if different teams could implement two use cases independently, they belong to separate
workflow modules.

A workflow module bundles everything it needs to run in its environment, a Spring Boot container or a
Jakarta EE application server for instance, configuration and dependencies alike, as if it were a
standalone application. Each workflow module should therefore be an independent Maven or Gradle
module (JAR) carrying its own classes and resources such as its BPMN files.

Encapsulation at the workflow-module level does not imply separation at runtime. Whether a module is
isolated while it runs depends on the platform.

## What is a workflow module good for?

1. **Encapsulation.** A workflow module never interacts with another one directly, only through
   well-defined APIs. The concept makes that boundary explicit and forces you to think about where one
   use case ends and the next one begins. Changes to one use case are then less likely to break
   another, which is a core goal of hexagonal architecture.
1. **Avoiding name clashes.** When several teams build several processes, BPMN identifiers such as
   process IDs and message names collide sooner or later. Traditionally, that calls for coordination
   between teams. Workflow modules remove the need: identifiers are mapped to a dedicated scope of
   visibility (e.g. multi-tenancy) or transparently prefixed.
1. **Scopes of visibility.** Some BPMS support scopes of visibility, and each workflow module maps to
   its own. Operators then see only the workflows they are responsible for, which simplifies their
   daily business.
1. **Runtime separation.** A workflow module may be isolated at runtime by a dedicated classloader.
   Whether that is possible depends on the platform VanillaBP runs on: currently none of them does it,
   but this may change.

## Do I need to define a workflow module?

Yes. Communication with the underlying BPMS needs one. At a minimum, your entire business process
application forms a single workflow module. Other systems know the same idea for similar reasons,
Kafka's consumer group IDs for example.

If your application covers several business use cases, splitting them into separate workflow modules
is your decision. For readability and maintainability you should introduce modules with clearly
defined boundaries (internal APIs and the like) anyway, and wherever that matches your mental model,
mark them as workflow modules.

## Building a workflow module

### Maven / Gradle

Each workflow module is an independent Maven or Gradle module (JAR). If it represents a single use
case rather than the entire application, as in a multi-module setup, follow these rules:

1. Only add dependencies required to satisfy the compiler. Runtime dependencies must be provided by
   the main application module.
1. Runtime dependencies used exclusively for tests must have scope `test`.
1. The workflow module should be an encapsulated bundle containing:
   1. Classes implementing the use case.
   1. BPMS resources (BPMN files, etc.) driving or driven by those classes (see [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)).
   1. Configuration files required only by the workflow module (see [Configuration](#configuration)).

### Publishing a workflow module

A module which is consumed by an application it does not know has to make itself usable without that
application knowing anything about it. What that takes is platform-specific and answered on both
platform pages: [Spring Boot](Workflow-modules-in-Spring-Boot#publishing-a-workflow-module-it-brings-its-own-wiring)
and [Quarkus](Workflow-modules-in-Quarkus#publishing-a-workflow-module).

### Workflow module ID

Each workflow module has its own ID. This identifier is used to define scopes of visibility and to
avoid name clashes. Choose an ID that clearly names the use case implemented by the module.

The ID is visible to people in some contexts, to operators for instance. It should therefore not only
identify the module uniquely but also convey its purpose without further context. Where abbreviations
are unavoidable, combine them with a prefix well known in your organization, so that people
unfamiliar with the abbreviation can still find the documentation behind it.

Examples for the use case *loan approval* in the *online banking* department:

1. *loan-approval*, a self-explanatory ID
1. *onlinebanking-loan-approval*, a self-explanatory ID with a context prefix
1. *onlinebanking-la*, a context prefix with the shortcut `la`, which must be well known within the online banking team
1. *ob-la*, the shortcuts `ob` (online banking) and `la` (loan approval), both of which must be well known within the organization

The ID must not contain characters any of the involved systems rejects, so stick to alphanumeric
characters, hyphens and underscores. The systems involved are:

1. *File system:* The ID may be used as a directory name.
1. *BPMS tenant ID:* The ID may be used as a tenant identifier in the BPMS.
1. *BPMN element IDs:* If the BPMS does not support multi-tenancy, the ID may be used as a prefix for BPMN element IDs (process IDs, message IDs, etc.) to avoid name clashes.

## How name clashes are avoided

If you do not want to think about this now, configure nothing: every adapter scopes a workflow module the way its
own BPMS does it, which on Camunda 7 and Camunda 8 is a tenant named after the module. Read on when your cluster
has no multi-tenancy, when your BPMS vendor charges per tenant, or when you are upgrading an application from
VanillaBP 1.

Two workflow modules may legitimately use the same BPMN process id, message name or task definition, so something has
to scope them apart. Which mechanism is used is configured per adapter and resolvable per workflow module and workflow [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#9-identifiers-are-scoped-at-the-bpms-boundary-and-nowhere-else):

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
| `use-prefix` | VanillaBP prefixes the identifiers with the workflow module id before they reach the BPMS and strips the prefix off again on the way back. No tenant is involved, which is the point: BPMS vendors license per tenant. |
| `none` | nothing is scoped: you guarantee that your identifiers are unique across all of your workflow modules. |

### What applies if you configure nothing

`by-adapter`, on every adapter. That is what VanillaBP 1 deployed: a tenant named after the workflow module, on
Camunda 7 as well as on Camunda 8. An application upgrading from version 1 without touching its configuration
therefore keeps addressing the workflows it started back then, which is the whole reason the default is not a matter
of taste. What differs is what each BPMS asks for in return:

| Adapter | What `by-adapter` deploys | What the BPMS needs for it |
|---|---|---|
| Camunda 7 | a tenant named after the workflow module | nothing: a tenant id is an attribute of the deployment there |
| Camunda 8 | a tenant named after the workflow module | multi-tenancy enabled and the tenant present in the cluster, which a cluster from the stock image is not. The boot then ends naming the ways out |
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

Where `by-adapter` applies, the adapter asks the BPMS about the tenant before deploying, and what it does with the
answer depends on what a tenant IS there. A BPMS which has to know a tenant before anything is deployed into it
fails the boot with a message naming the property to change, rather than passing the engine's raw rejection on; a
BPMS where a tenant is merely an attribute of the deployment accepts any name and at most warns. Which of the two
yours is, and what its message asks for, is on [its wiki](BPMS-adapters).

### What prefixing does, and what it does not

Prefixing is transparent: your business code, your `ProcessService` calls, your BPMN files and your configuration
all keep the plain identifiers. Only the BPMS sees the prefixed ones. The separator is `__` (two underscores, legal in
a BPMN element id):

| Identifier | Deployed as |
|---|---|
| BPMN process id `RiskAssessment` | `loan-approval__RiskAssessment` |
| message name `PaymentReceived` | `loan-approval__PaymentReceived` |
| error code `PAYMENT_FAILED` | `loan-approval__PAYMENT_FAILED` |
| signal name / escalation code | prefixed likewise |
| task definition `scoreApplicant` | `loan-approval__RiskAssessment__scoreApplicant` |

A task definition additionally carries its BPMN process, because reusing one task implementation across processes
is an anti-pattern. If you do it deliberately, switch that part off with
`prefix-task-definitions-per-process: false`; the module part always stays.

Two guardrails protect you at startup: a workflow module id must not contain `__`, and two different processes must
not end up under the same identifier, which is the [next section](#two-workflow-modules-under-one-process-id). Both
fail the boot naming what to rename. Not every identifier needs
prefixing on every BPMS either: each [adapter's wiki](BPMS-adapters) documents what it rewrites and why (Camunda 7,
for example, leaves task definitions alone because they are process-local there).

### Two workflow modules under one process id

Whatever mode you choose, two BPMN processes of your application must not reach the BPMS under one identifier. This one
clash loses a model: the BPMS keeps one definition under that identifier and not the other, so one of the two workflow
modules would run on a model nobody deployed. VanillaBP therefore **fails the boot** here. Every other name clash it finds is a
warning, because nothing is lost there: two workflow modules sharing a message name keep both models and only make
the name ambiguous, which an application may have arranged on purpose.

The message names both workflow modules, both process ids as your BPMN files write them, the identifier the two share,
the mode which produced it and the property key which sets that mode, so you can act without reading this page:

```
Two BPMN processes deployed to adapter 'camunda7' reach the BPMS under the SAME identifier! The BPMS keeps one definition under that identifier and loses the other, so one of the two workflow modules would run on a model nobody deployed.
What collides:
  - BPMN process 'RiskAssessment' of workflow module 'loan-approval' (mode 'none', vanillabp.adapters.camunda7.name-clash-avoidance) and BPMN process 'RiskAssessment' of workflow module 'payment-handling' (mode 'none', vanillabp.adapters.camunda7.name-clash-avoidance) both reach the BPMS as 'RiskAssessment'
What to change:
  - where the mode is 'none': nothing is scoped, so two workflow modules using one BPMN process id share the definition. Put the module id in front of it with 'vanillabp.adapters.camunda7.name-clash-avoidance: use-prefix', let the BPMS keep the modules apart with 'vanillabp.adapters.camunda7.name-clash-avoidance: by-adapter', or rename one of the two BPMN processes
```

A workflow module is deployed on its own, so the boot ends while the **second** of the two modules deploys and the
first one is already in the BPMS. That is deliberate: an application which starts with two modules silently sharing a
process id is worse than one which stops and says which two met. Deploy again once you have renamed one side.

What counts as a clash depends on the mode, and the modes do not behave alike:

| Mode | When two modules collide |
|---|---|
| `none` | whenever they use the same process id. Nothing is scoped, so the two ids are one id |
| `use-prefix` | only where the composition is ambiguous: module `a` with process `b` reaches the BPMS as `a__b`, and so does any module with a process literally named `a__b` |
| `by-adapter` | only where the BPMS would deploy both modules into one scope. The adapter answers that question, because the scope is its business: the Camunda adapters compare the tenants they would really use, and a BPMS without isolation of its own reports every such pair |

The mode is resolvable per workflow module and per workflow, so the two sides of a clash may well run under different
modes, and then the message names a mode per side. That also makes a clash inside a single workflow module possible:
process `x` under `use-prefix` reaches the BPMS as `m__x`, and a process of the same module literally named `m__x`
under `none` reaches it as `m__x` too. Only a rename helps there, because both processes are scoped by the same
module.

An adapter-wide `tenant-id` is the one `by-adapter` case worth knowing about: it puts every workflow module of the
application into one tenant, so the tenant stops separating anything and your process ids have to be unique across
modules again. Set the tenant per workflow module
(`vanillabp.workflow-modules.<module>.adapters.<id>.tenant-id`) if you meant to name it yourself.

### And what the BPMS already holds

The guardrails above look at the workflow modules this application deploys. They cannot see what
somebody else deployed into the same engine or cluster before: another application's BPMN process id,
a decision id of a module nobody has touched in years. Your deployment then succeeds and the BPMS
alone decides which side a start or a message reaches.

So the adapter asks. Where its BPMS can be searched for the identifiers it holds, it asks for the ones
this workflow module is about to deploy, and what comes back is a warning per workflow module naming
both sides: what you call the identifier, what the BPMS sees instead, the mode and the property which
produced that form, and whatever the adapter could find out about the holder. The fix it names depends
on the mode, because each mode leaves a different way out. Under `use-prefix` the prefix already
carries your workflow module id, so the other side uses the same id and one of the two has to be
renamed. Under `none` nothing is scoped at all, and prefixing or a tenant is what frees the name.
Under `by-adapter` both applications deploy into the same scope of the BPMS, so the `tenant-id` of the
two is what to compare.

A warning here may well name a deployment which is perfectly fine, namely your own from an earlier
version of the same application. No engine records which application deployed a definition, so the
adapter often cannot rule that out, and the line then says so in as many words. Read it before you
rename anything. Nothing about the check ends a boot: the deployment on the other side may
belong to an application which is running correctly, and stopping yours would not help it.

What a search answers is a BPMN process id and a DMN decision id, on Camunda 7 and on Camunda 8. A
message name, a signal name, a BPMN error code and an escalation code are in no index, which is not
the same as nobody being able to answer: those names live in the BPMN model, and a BPMS hands its
models back. Reading every model a BPMS holds is what VanillaBP will not do, because that is one read
per version and the number of versions only grows, so a start would get slower every year. Where a
model is read anyway, the question is free, and the next two checks are exactly that. A task
definition is read off a model too, and whether it is scoped at all depends on the BPMS: on Camunda 7
task definitions are process-local and stay as you wrote them, while a Camunda 8 job type is what a
worker subscribes to cluster-wide and is prefixed. The Process-Engine-API answers nothing,
because its API has no read operation. The [adapter pages](BPMS-adapters) say which question each
adapter puts.

### When two of your own workflow modules share a name

The same name can collide without any other application being involved. Two of your workflow modules
may declare the same message name, the same signal name, the same BPMN error code, the same escalation
code or, where your BPMS scopes them, the same task definition, and under `use-prefix` that is
harmless, because each name carries its own module id.
Under `none` nothing is scoped, and under `by-adapter` with one `tenant-id` configured for the whole
adapter every module lands in the same tenant: the BPMS then sees one name where you mean two, a
message correlated for one module can reach a workflow of the other, and a signal broadcast reaches
both.

A shared task definition is the most expensive of these on a BPMS where a task definition is a job
type a worker subscribes to cluster-wide, which Camunda 8's is: under `none` two modules end up with
one job type, and the worker of one module fetches the jobs of the other. Two processes of ONE module
sharing a task definition is not reported - by default their names differ by the process anyway, and
where you switched `prefix-task-definitions-per-process` off you said so deliberately.

VanillaBP reports that while the modules deploy, with a warning naming both modules, the name, the
form the BPMS sees and the way out. It is a warning and not a boot failure, because both models stay
as they are and two modules sharing a name can be a deliberate design - one module broadcasting a
signal the other one catches. Under `by-adapter` the warning says one more thing: whether your BPMS
really keeps the two modules apart is its own isolation, which VanillaBP does not see, so that line is
a question and may be harmless. Several processes of ONE workflow module sharing a name is never
reported: the scope of such a name is the module, and processes inside it are meant to share.

### And the name a module deployed years ago

A message name lives in the model, so a name you removed from your models is still there in the
versions the BPMS holds, and nothing but those models records it. A job type of such a version is not
even dormant: it is live for as long as workflows run on that version. While VanillaBP checks whether you
still serve the older versions a BPMS holds, it reads those models anyway, so it reads their names too
and holds them against what your modules declare today. A held version of the module which still uses
the name is your own model carried forward and stays quiet. A held version of ANOTHER module carrying
a name your current deployment uses is the warning, and it says how many workflows still run on that
version, because that is what decides how urgent it is.

Nobody can change a model the BPMS already holds, so the way out is on the side being deployed: rename
there, or scope the modules apart. And there is one thing this cannot see: a workflow module your
application no longer deploys at all is not asked about, so the names of its held versions stay
invisible.

### Changing the mode later is a BPMS migration

Switching a running application from `by-adapter` to `use-prefix` is not a configuration change: the identifiers
the BPMS knows would change, and workflows started earlier would no longer be found. Use VanillaBP's
[BPMS migration](BPMS-migration#leaving-tenants-behind) instead, with a second adapter id which differs only in this
setting.

## Where VanillaBP looks for BPMN files

The BPMN files of a workflow module are read from a *resources location*, which normally needs no configuration: it follows a convention derived from the classpath. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#8-what-a-convention-can-derive-is-not-configured-and-what-is-wrong-is-said-at-startup)

| Situation | BPMN location |
|---|---|
| several workflow modules, or a single one shipped as its own artifact | `classpath*:<workflow-module-id>/processes/<adapter-id>` |
| exactly one workflow module, declared by the application's MAIN artifact | `classpath*:<workflow-module-id>/processes/<adapter-id>`, and `classpath*:processes/<adapter-id>` if the first holds nothing |

The second row names two locations for one reason: a workflow module tested inside ITS OWN Maven module is the main artifact of that test, while its files sit where the packaged application needs them, below the module ID. Both are searched, the module's own location first, and the first one holding BPMN files wins, so a process is never deployed twice. It is the same rule the module's [configuration files](#configuration) follow.

The main artifact is the JAR or directory your application class comes from, and the file `META-INF/workflow-module` has to be part of it. In Spring Boot it is recognised the same way under `mvn spring-boot:run`, with `java -jar` of the repackaged JAR, and with that JAR unpacked. In the repackaged JAR the classes sit below `BOOT-INF/classes/` while `META-INF/workflow-module` stays at the top, and both still count as one artifact. Quarkus decides it while the application is built, so a `fast-jar` and an `uber-jar` behave like `mvn quarkus:dev`.

The location is adapter-specific on purpose: BPMN models usually carry BPMS-specific attributes, and keeping one directory per adapter is what makes a later [BPMS migration](BPMS-migration) (both BPMS running side by side) possible without touching the files. The adapter ID directory carries the ID, not the type: during a migration `processes/camunda7` and `processes/camunda8` (or `processes/old-bpms` and `processes/new-bpms`) sit next to each other.

Deviating from the convention is a matter of one property, resolved in this order:

1. `vanillabp.workflow-modules.<module>.adapters.<id>.resources-location` — an explicit location for that module and adapter (BPMS-specific BPMN),
1. `vanillabp.adapters.<id>.resources-location` — one location for that adapter, whatever module a process belongs to,
1. `vanillabp.resources-location` — one location for BPMN which is not specific to any BPMS,
1. the convention above.

The key belongs to the [four levels](Spring-Boot-integration#configure-the-adapters) an adapter setting can be written at, but only these two are read. VanillaBP finds the files before it knows which process or which task is in them, so a location written at a workflow or at a task could never be reached.

If a location contains no BPMN file, booting is not aborted (the module may deliver its BPMN later): a warning names the locations which were searched and the property to override them. A workflow module NONE of its adapters found files for is reported as an error, because nothing of that module can run and the failure would otherwise arrive much later, from the BPMS, as an unknown process. Where the convention chose the locations, that message also says whether the module was seen as the application's own artifact, so you know whether `classpath*:processes/<adapter-id>` was searched.

### Decision tables travel with the processes calling them

A `.dmn` file at the same location is deployed with the module, to the same BPMS, in the same deployment. A business rule task of your model therefore finds its decision because the boot which deployed the process deployed the decision as well, and nothing has to be deployed by hand or by a second mechanism.

What a decision does is what DMN says it does: it reads process variables and writes new ones. Reading the result back is nothing new either. A service task following the business rule task receives it like any other variable, through a `@ParamName` parameter of the `@WorkflowTask` method, and what the workflow has to remember about it your handler writes into the [workflow aggregate](Workflow-aggregates). Where the decision only steers the model, a gateway reads the variable directly and no Java code is involved at all.

A decision table alone is not deployed. A module without an executable BPMN process is skipped entirely, its decision tables included, and the boot says so: a decision belongs to the processes calling it.

Prefixing renames your decisions as well. Where the module is scoped by [prefixes](#how-name-clashes-are-avoided) rather than by an isolation of the BPMS, the decision ids of your files are rewritten like the process ids, and the reference of the business rule task is rewritten with them. What breaks under that mode is a business rule task pointing at a decision this module does NOT deploy, one deployed by hand or owned by another application: the reference is rewritten, the decision in the BPMS is not. Deploy the decision with the module, or scope the module by tenant (`by-adapter`, the default), where nothing is rewritten.

Which attributes a business rule task carries is BPMS-specific, so the adapter's wiki says how to model one: [Camunda 7](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki), [Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki).

## Configuration

Application platforms such as Spring Boot or Quarkus keep their configuration in property files such as `application.yaml`: some properties are shared across all environments, others are specific to one (local, development, production). A runtime *profile* selects the active configuration, for instance with `java -Dspring.profiles.active=prod`, and profile-specific files such as `application-prod.yaml` add to or override the common ones.

Since a workflow module is an encapsulated application for one use case, configuration used only by that module should stay inside it. Otherwise the configuration of a use case is scattered across Maven or Gradle modules and becomes hard to understand and maintain.

VanillaBP platform integrations extend the platform's configuration mechanism to load additional property files shipped with the workflow module. Such a file is named after the workflow module ID instead of `application`. Profiles work as usual. Examples:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Every property only the *loan approval* workflow module needs belongs in one of these files. Properties derived from a common one, a URL whose hostname differs per environment for instance, are built by substitution:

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

A workflow module file carries defaults. Everything the application configures wins over it, whichever file the application uses. That is what makes the substitution above work in both directions: the module reads a value the application set, and the application overrides a value the module shipped. From strongest to weakest:

1. system properties
1. environment variables
1. the configuration of the application, wherever it lives (its classpath, a file next to the runner, an imported location)
1. `loan-approval-prod.yaml` / `loan-approval-prod.properties`
1. `loan-approval.yaml` / `loan-approval.properties`

Only the module's own profile-specific file beats its plain one. Both platforms answer this the same way; the exact ordering of the files *within* one of these groups is the platform's own and is written out per platform: [Spring Boot](Workflow-modules-in-Spring-Boot#priority), [Quarkus](Workflow-modules-in-Quarkus#priority).

Property loading mechanisms and conventions are platform-specific, so the pages below carry the detail.

### The levels a setting is written at

Many settings are not written once for the whole application. The same key may be written again for a workflow module, for a single workflow and for a single task, and the most specific place which writes it is the one which counts. What a level says nothing about stays what the level above it says, key by key, so a workflow changes one value and keeps the rest. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#7-an-adapter-setting-is-resolved-from-the-most-specific-place-which-sets-it)

A setting of a BPMS adapter names that adapter at every level, from the most specific place to the most general one:

1. `vanillabp.workflow-modules.<module>.workflows.<workflow>.tasks.<task>.adapters.<adapter>.<key>`
1. `vanillabp.workflow-modules.<module>.workflows.<workflow>.adapters.<adapter>.<key>`
1. `vanillabp.workflow-modules.<module>.adapters.<adapter>.<key>`
1. `vanillabp.adapters.<adapter>.<key>`

Whether a [repeated delivery](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again) runs your handler again knows all four. Switched off for the whole BPMS, switched back on for the one task you would rather not run twice:

```yaml
vanillabp:
  adapters:
    my-bpms:
      deduplicate-deliveries: false
  workflow-modules:
    loan-approval:
      workflows:
        LoanApproval:
          tasks:
            scoreApplicant:
              adapters:
                my-bpms:
                  deduplicate-deliveries: true
```

A setting which is not about a BPMS has the same levels without the adapter in the path. How long a task may stay open is one of them, `vanillabp.delivery.max-task-age`, and a workflow module, a workflow and a single task may each say something else about it: [an open task and how old it is](Workflow-tasks#an-open-task-and-how-old-it-is).

`vanillabp.prioritized-adapters`, the list which says [which BPMS serves a workflow](BPMS-migration), is written without an adapter in the path as well. The application, a workflow module and a workflow may each name a list, and the most specific one which names anything counts: a workflow which names one adapter has that one and no other, whatever its module says, because a list replaces the list above it instead of adding to it. A level which names nothing leaves the list above it alone, so an empty list is how a level keeps out of the decision. Below the workflow there is nothing, because a workflow runs in one BPMS and its tasks cannot each pick another.

Not every setting knows every level, and a level a setting does not know is answered in one of two ways. A level the setting simply does not read costs nothing: the line stands in your configuration and nothing happens. A level the setting forbids ends the startup, and the message names the place the line stands at and the key it belongs under. Everything else a start noticed about your configuration stands in one block at the end of it: [what a start says about itself](Observability#what-a-start-says-about-itself).

Four settings end at the workflow and forbid what lies below it: `outfaded-versions` and `outfaded-versions-in-use`, the [versions of a process](Workflow-tasks#versions-of-a-process) this application does not serve any more, and `name-clash-avoidance` together with `prefix-task-definitions-per-process`. A BPMS counts versions and names per process, so the tasks inside a process have none of their own to fade out or to keep apart. A line written at a task ends the startup, and the message names every misplaced line at once and the key each one belongs under.

`resources-location` stops one level higher still and forbids what lies below. It is read for a workflow module and for an adapter and nowhere else, because VanillaBP reads the BPMN files before it knows which process or which task is in them, see [where VanillaBP looks for BPMN files](#where-vanillabp-looks-for-bpmn-files). A line written at a workflow or at a task ends the startup, and the message names the two keys the location belongs at.

`allow-full-sync-with-bpms` forbids the other way round. The permission to share a whole [workflow aggregate](Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms) with the BPMS belongs at the workflow, and the same line at a workflow module, in an adapter section or at the application ends the startup. Taken from above it would cover the workflow somebody adds to that module next week, and that is the workflow nobody looked at.

`accept-expressions-in-the-model` is the opposite case. It says that somebody looked at the expressions of a model and meant them, so the start stops [naming them](Workflow-aggregates#what-the-start-says-about-your-expressions). It lets nothing leave the application and changes no behavior. A team may therefore decide it for the whole application as easily as for one process. It is read at three levels without an adapter in the path, and the most specific one wins:

1. `vanillabp.workflow-modules.<module>.workflows.<workflow>.accept-expressions-in-the-model`
1. `vanillabp.workflow-modules.<module>.accept-expressions-in-the-model`
1. `vanillabp.accept-expressions-in-the-model`

Accepted for a whole workflow module, but still named for the one process you want to clean up:

```yaml
vanillabp:
  workflow-modules:
    loan-approval:
      accept-expressions-in-the-model: true
      workflows:
        LoanApproval:
          accept-expressions-in-the-model: false
```

Nothing is accepted where no level says anything.

The two settings of the delivery section which forbid what lies below them do so for reasons of their own. `vanillabp.delivery.retention` is read for the whole application: one cleanup per store deletes records by age across the whole table, and it asks for one period before it knows whose records it is about, so a period per workflow module would promise something no store could keep. `vanillabp.delivery.release-on-workflow-end` stops at the workflow module, because what it decides is a listener your BPMS attaches to a whole deployed process, and a process is deployed for its module rather than for one workflow or one task. Written lower, either of them ends the startup with a message naming every misplaced line and the key it belongs under.

`implemented-externally`, which says that something else serves a task, knows all eight places: each of the four levels, with and without an adapter in the path. Written above the task it covers only the tasks without a method, and a task with a method keeps it: [a task something else serves](Workflow-tasks#a-task-something-else-serves).

Which levels a setting knows is therefore written where that setting itself is described, on this wiki or in [your adapter's wiki](BPMS-adapters). Read it there for each setting instead of counting on all four.

## Platforms

How a workflow module is defined is written out per platform:

1. [Spring Boot](Workflow-modules-in-Spring-Boot)
1. [Quarkus](Workflow-modules-in-Quarkus)
