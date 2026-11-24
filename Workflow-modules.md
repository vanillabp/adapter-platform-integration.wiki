For each use case, the BPMN model and its implementation form one unit, called a *workflow module*.
A simple application has a single workflow module. A typical application has several, one for each
use case. If you only want to get going, the two [platform pages](#platforms) at the bottom show
how to define one in a project. The rest of this page explains why the concept exists and what you
gain from it.

1. [What is a workflow module?](#what-is-a-workflow-module)<br>
   What the unit is, and how to tell where one use case ends and the next one begins.
1. [What is a workflow module good for?](#what-is-a-workflow-module-good-for)<br>
   The four things you gain, most of all encapsulation and no name clashes.
1. [Do I need to define a workflow module?](#do-i-need-to-define-a-workflow-module)<br>
   Yes, at least one. Whether you want more than one is up to you.
1. [Building a workflow module](#building-a-workflow-module)<br>
   The Maven or Gradle module, what belongs in it, how to publish it, and how to choose its ID.
1. [How name clashes are avoided](#how-name-clashes-are-avoided)<br>
   The three modes, what each BPMS needs for them, and why changing the mode later is a migration.
1. [Where VanillaBP looks for BPMN files](#where-vanillabp-looks-for-bpmn-files)<br>
   The convention which normally needs no configuration, the one property which overrides it, and
   the decision tables which go along with the processes which call them.
1. [Configuration](#configuration)<br>
   The configuration files a module ships, which one wins, and the levels at which you can write a
   single setting.
1. [Platforms](#platforms)<br>
   Where to continue for Spring Boot and for Quarkus.

## What is a workflow module?

Take a taxi ride. The ride itself is the main workflow. Changing the pickup time or canceling the
ride are secondary workflows.

In hexagonal architecture, use cases talk to each other through interfaces, if they talk at all. So
you decide which parts of your application form independent workflow modules. A rule of thumb: if
different teams could build two use cases independently, they belong to separate workflow modules.

A workflow module bundles everything it needs to run in its environment, for instance a Spring Boot
container or a Jakarta EE application server. That includes configuration and dependencies, as if
it were a standalone application. So each workflow module should be an independent Maven or Gradle
module (JAR). It carries its own classes and resources, such as its BPMN files.

Think of a workflow module as a complete application of its own which just cannot run alone. It
relies on nothing the hosting application provides, except resources the application shares on
purpose, such as the data source. Everything else it needs, it brings itself: its beans, its
configuration, its REST endpoints, its user interface. Taking the module in as a dependency is all
an application has to do. That is what lets one application host several workflow modules, and
lets a module move to another application without changes.

Encapsulation at the level of the workflow module does not mean separation at runtime. Whether a
module is isolated while it runs depends on the platform.

## What is a workflow module good for?

1. **Encapsulation.** A workflow module never talks to another one directly, only through
   well-defined APIs. The concept makes that boundary visible. It makes you think about where one
   use case ends and the next one begins. Then a change to one use case is less likely to break
   another. That is a main goal of hexagonal architecture.
1. **Avoiding name clashes.** When several teams build several processes, BPMN identifiers such as
   process IDs and message names clash sooner or later. Usually the teams then have to agree with
   each other. Workflow modules remove that need. The identifiers are mapped to their own scope of
   visibility (e.g. multi-tenancy), or VanillaBP adds a prefix to them without you noticing.
1. **Scopes of visibility.** Some BPMS (business process management systems) support scopes of
   visibility, and each workflow module maps to its own scope. Operators then see only the
   workflows they are responsible for, which makes their daily work easier.
1. **Runtime separation.** A workflow module may be isolated at runtime by its own classloader.
   Whether that is possible depends on the platform VanillaBP runs on. Today none of them does it,
   but this may change.

## Do I need to define a workflow module?

Yes. Talking to the BPMS needs one. At the least, your whole business process application forms a
single workflow module. Other systems use the same idea for similar reasons, for example the
consumer group IDs of Kafka.

If your application covers several business use cases, you decide whether to split them into
separate workflow modules. For readability and maintenance, you should create modules with clear
boundaries anyway (internal APIs and the like). Wherever such a module matches your mental model,
mark it as a workflow module.

## Building a workflow module

### Maven / Gradle

Each workflow module is an independent Maven or Gradle module (JAR). It may stand for a single use
case and not the whole application, as in a setup with several modules. Then follow these rules:

1. Only add the dependencies the compiler needs. The main application module must provide the
   runtime dependencies.
1. Runtime dependencies which only tests use must have scope `test`.
1. The workflow module should be an encapsulated bundle which contains:
   1. Classes which implement the use case.
   1. BPMS resources (BPMN files, etc.) which drive those classes or are driven by them (see [VanillaBP SPI](https://github.com/vanillabp/spi-for-java)).
   1. Configuration files which only the workflow module needs (see [Configuration](#configuration)).

How to test a workflow module, from a unit test of a workflow service to a real case on a real
BPMS, is on [Testing a workflow module](Testing).

### Publishing a workflow module

Sometimes an application uses a module, but the application does not know the module. Then the
module has to make itself usable, without the application knowing anything about it. What that
takes depends on the platform. Both platform pages explain it:
[Spring Boot](Workflow-modules-in-Spring-Boot#publishing-a-workflow-module-it-brings-its-own-wiring)
and [Quarkus](Workflow-modules-in-Quarkus#publishing-a-workflow-module).

### Workflow module ID

Each workflow module has its own ID. This identifier defines scopes of visibility and avoids name
clashes. Choose an ID which clearly names the use case the module implements.

In some places people see the ID, operators for instance. So it should not only identify the module
uniquely. It should also tell its purpose without more context. If you cannot avoid abbreviations,
combine them with a prefix which is well known in your organization. Then people who do not know the
abbreviation can still find the documentation behind it.

Examples for the use case *loan approval* in the *online banking* department:

1. *loan-approval*, an ID which explains itself
1. *onlinebanking-loan-approval*, an ID which explains itself, with a context prefix
1. *onlinebanking-la*, a context prefix with the short form `la`, which must be well known in the online banking team
1. *ob-la*, the short forms `ob` (online banking) and `la` (loan approval), which must both be well known in the organization

The ID must not contain characters which any of the involved systems rejects. So use only letters,
digits, hyphens and underscores. The systems involved are:

1. *File system:* The ID may be used as a directory name.
1. *BPMS tenant ID:* The ID may be used as a tenant identifier in the BPMS.
1. *BPMN element IDs:* If the BPMS does not support multi-tenancy, the ID may be used as a prefix for BPMN element IDs (process IDs, message IDs, etc.) to avoid name clashes.

## How name clashes are avoided

If you do not want to think about this now, configure nothing. Every adapter then scopes a workflow
module the way its own BPMS does it. On Camunda 7 and Camunda 8, that is a tenant named after the
module. Read on if your cluster has no multi-tenancy, if your BPMS vendor charges per tenant, or if
you upgrade an application from VanillaBP 1.

Two workflow modules may use the same BPMN process id, message name or task definition, and that is
allowed. So something has to keep them apart. You choose the mechanism per adapter, and you can
change it per workflow module and per workflow [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#9-identifiers-are-scoped-at-the-bpms-boundary-and-nowhere-else):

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
| `by-adapter` | the BPMS uses its own isolation. Camunda 7 and Camunda 8 deploy a workflow module under a *tenant* named after the module (you can change the name with the adapter's `tenant-id`). A BPMS without such a mechanism rejects this mode at startup and names the other choices. |
| `use-prefix` | VanillaBP puts the workflow module id in front of the identifiers before they reach the BPMS. On the way back, it removes the prefix again. No tenant is involved, and that is the point: BPMS vendors charge licenses per tenant. |
| `none` | nothing is scoped. You guarantee that your identifiers are unique across all your workflow modules. |

### What applies if you configure nothing

`by-adapter`, on every adapter. That is what VanillaBP 1 deployed: a tenant named after the workflow
module, on Camunda 7 as well as on Camunda 8. So an application which upgrades from version 1
without touching its configuration still reaches the workflows it started back then. That is the
whole reason for the default, and not a matter of taste. What differs is what each BPMS needs for
it:

| Adapter | What `by-adapter` deploys | What the BPMS needs for it |
|---|---|---|
| Camunda 7 | a tenant named after the workflow module | nothing: there, a tenant id is an attribute of the deployment |
| Camunda 8 | a tenant named after the workflow module | multi-tenancy switched on and the tenant present in the cluster. A cluster from the standard image has neither. The boot then ends and names the ways out |
| Process-Engine-API | nothing it could deploy | that BPMS has no isolation of its own. So the adapter refuses the mode, and the boot ends until you choose `use-prefix` or `none` |

`none` protects nothing. So at startup, each adapter logs a WARN per workflow module for it. The
WARN names the choices its BPMS offers instead. If your identifiers really are unique across all
workflow modules, `none` is a valid answer. Say so once with the adapter's
`accept-unscoped-identifiers: true`, and the warning is gone. That property is an
acknowledgement, not a setting of the log level. The decision stays visible in the configuration
and does not disappear in a log filter.

### A configured tenant which no mode uses

`vanillabp.adapters.<adapter-id>.tenant-id` only names the tenant of `by-adapter`. Suppose you configure one,
but the mode is `none` or `use-prefix` everywhere. That is a contradiction: the deployment would use
no tenant at all and ignore the name without a word. So the boot **fails** and names both ways out.
Remove the tenant property, or set the mode to `by-adapter`. You can set it for the whole adapter or
for a single workflow module, and one module is enough to put the tenant to use.

### And what the BPMS says about the tenant

Where `by-adapter` applies, the adapter asks the BPMS about the tenant before it deploys. What it
does with the answer depends on what a tenant IS in that BPMS. Some BPMS have to know a tenant
before anything is deployed into it. There, the boot fails with a message which names the property
to change, instead of passing on the raw error of the engine. In other BPMS, a tenant is only an
attribute of the deployment. Such a BPMS accepts any name and at most warns. Which kind yours is,
and what its message asks for, is on [its wiki](BPMS-adapters).

### What prefixing does, and what it does not

Prefixing is invisible to you. Your business code, your `ProcessService` calls, your BPMN files and
your configuration all keep the plain identifiers. Only the BPMS sees the prefixed ones. The
separator is `__` (two underscores, which are allowed in a BPMN element id):

| Identifier | Deployed as |
|---|---|
| BPMN process id `RiskAssessment` | `loan-approval__RiskAssessment` |
| message name `PaymentReceived` | `loan-approval__PaymentReceived` |
| error code `PAYMENT_FAILED` | `loan-approval__PAYMENT_FAILED` |
| signal name / escalation code | prefixed the same way |
| task definition `scoreApplicant` | `loan-approval__RiskAssessment__scoreApplicant` |

A task definition also carries its BPMN process. The reason: using one task implementation in
several processes is an anti-pattern. If you do it on purpose, switch that part off with
`prefix-task-definitions-per-process: false`. The module part always stays.

Two checks protect you at startup. A workflow module id must not contain `__`. And two different
processes must not end up under the same identifier, see the
[next section](#two-workflow-modules-under-one-process-id). Both fail the boot and name what to
rename. Also, not every identifier needs a prefix on every BPMS. Each [adapter's wiki](BPMS-adapters)
documents what it rewrites and why. Camunda 7, for example, leaves task definitions alone, because
there they are local to the process.

### Two workflow modules under one process id

Whatever mode you choose, two BPMN processes of your application must not reach the BPMS under one
identifier. This one clash loses a model. The BPMS keeps only one definition under that identifier,
so one of the two workflow modules would run on a model nobody deployed. So VanillaBP **fails the
boot** here. Every other name clash it finds is a warning, because nothing is lost there. If two
workflow modules share a message name, both models stay. Only the name becomes ambiguous, and an
application may have done that on purpose.

The message names both workflow modules and both process ids as your BPMN files write them. It also
names the identifier the two share, the mode which produced it and the property key which sets that
mode. So you can act without reading this page:

```
Two BPMN processes deployed to adapter 'camunda7' reach the BPMS under the SAME identifier! The BPMS keeps one definition under that identifier and loses the other, so one of the two workflow modules would run on a model nobody deployed.
What collides:
  - BPMN process 'RiskAssessment' of workflow module 'loan-approval' (mode 'none', vanillabp.adapters.camunda7.name-clash-avoidance) and BPMN process 'RiskAssessment' of workflow module 'payment-handling' (mode 'none', vanillabp.adapters.camunda7.name-clash-avoidance) both reach the BPMS as 'RiskAssessment'
What to change:
  - where the mode is 'none': nothing is scoped, so two workflow modules using one BPMN process id share the definition. Put the module id in front of it with 'vanillabp.adapters.camunda7.name-clash-avoidance: use-prefix', let the BPMS keep the modules apart with 'vanillabp.adapters.camunda7.name-clash-avoidance: by-adapter', or rename one of the two BPMN processes
```

Each workflow module is deployed on its own. So the boot ends while the **second** of the two
modules deploys, and the first one is already in the BPMS. That is on purpose. An application which
starts with two modules that silently share a process id is worse than one which stops and says
which two met. Deploy again after you renamed one side.

What counts as a clash depends on the mode, and the modes do not behave the same way:

| Mode | When two modules collide |
|---|---|
| `none` | whenever they use the same process id. Nothing is scoped, so the two ids are one id |
| `use-prefix` | only where the combined name is ambiguous: module `a` with process `b` reaches the BPMS as `a__b`, and so does any module with a process which is really named `a__b` |
| `by-adapter` | only where the BPMS would deploy both modules into one scope. The adapter answers that question, because the scope is its job. The Camunda adapters compare the tenants they would really use. A BPMS without isolation of its own reports every such pair |

You can set the mode per workflow module and per workflow. So the two sides of a clash may run under
different modes, and then the message names a mode per side. This also makes a clash inside a
single workflow module possible. Process `x` under `use-prefix` reaches the BPMS as `m__x`. A
process of the same module which is really named `m__x` and runs under `none` reaches it as `m__x`
too. Only a rename helps there, because the same module scopes both processes.

One `by-adapter` case is worth knowing: a `tenant-id` for the whole adapter. It puts every workflow
module of the application into one tenant. Then the tenant no longer separates anything, and your
process ids have to be unique across modules again. If you meant to name the tenant yourself, set it
per workflow module (`vanillabp.workflow-modules.<workflow-module-id>.adapters.<adapter-id>.tenant-id`).

### And what the BPMS already holds

The checks above look at the workflow modules which this application deploys. They cannot see what
somebody else deployed into the same engine or cluster before. That may be the BPMN process id of
another application, or a decision id of a module nobody has touched in years. Your deployment
then succeeds, and the BPMS alone decides which side a start or a message reaches.

So the adapter asks. If its BPMS can be searched for the identifiers it holds, the adapter asks for
the ones this workflow module is about to deploy. What comes back is a warning per workflow module
which names both sides. It says what you call the identifier and what the BPMS sees instead. It
names the mode and the property which produced that form. And it says whatever the adapter could
find out about the holder. The fix it names depends on the mode, because each mode leaves a
different way out:

- Under `use-prefix`, the prefix already carries your workflow module id. So the other side uses
  the same id, and one of the two has to be renamed.
- Under `none`, nothing is scoped at all. A prefix or a tenant frees the name.
- Under `by-adapter`, both applications deploy into the same scope of the BPMS. So compare the
  `tenant-id` of the two.

A warning here may name a deployment which is perfectly fine: your own, from an earlier version of
the same application. No engine records which application deployed a definition. So the adapter
often cannot rule that out, and then the line says exactly that. Read it before you rename anything.
The check never ends a boot. The deployment on the other side may belong to an application which
runs correctly, and stopping yours would not help it.

A search answers for a BPMN process id and a DMN decision id, on Camunda 7 and on Camunda 8. A
message name, a signal name, a BPMN error code and an escalation code are in no index. But that does
not mean nobody can answer. Those names live in the BPMN model, and a BPMS gives its models back.
VanillaBP will not read every model a BPMS holds. That is one read per version, and the number of
versions only grows, so a start would get slower every year. Where a model is read anyway, the
question costs nothing, and the next two checks do exactly that. A task definition is read from a
model too. Whether it is scoped at all depends on the BPMS. On Camunda 7, task definitions are local
to the process and stay as you wrote them. On Camunda 8, a job type is what a worker subscribes to
across the whole cluster, and it gets a prefix. The Process-Engine-API answers nothing, because its
API has no read operation. The [adapter pages](BPMS-adapters) say which question each adapter asks.

### When two of your own workflow modules share a name

The same name can clash without any other application. Two of your workflow modules may declare the
same message name, signal name, BPMN error code or escalation code. Where your BPMS scopes task
definitions, they may also declare the same task definition. Under `use-prefix` this does no harm,
because each name carries its own module id. Under `none`, nothing is scoped. Under `by-adapter`
with one `tenant-id` for the whole adapter, every module ends up in the same tenant. In both cases
the BPMS sees one name where you mean two. A message correlated for one module can then reach a
workflow of the other, and a signal broadcast reaches both.

A shared task definition costs the most on a BPMS where a task definition is a job type which a
worker subscribes to across the whole cluster. Camunda 8 is such a BPMS. Under `none`, two modules
end up with one job type, and the worker of one module fetches the jobs of the other. Two processes
of ONE module which share a task definition are not reported. By default their names differ by the
process anyway. And if you switched `prefix-task-definitions-per-process` off, you did that on
purpose.

VanillaBP reports this while the modules deploy, with a warning. It names both modules, the name,
the form the BPMS sees and the way out. It is a warning and not a boot failure, because both models
stay as they are. Two modules may share a name by design, for example when one module broadcasts a
signal and the other one catches it. Under `by-adapter`, the warning says one more thing. Whether
your BPMS really keeps the two modules apart depends on its own isolation, which VanillaBP does not
see. So that line is a question and may be harmless. VanillaBP never reports several processes of
ONE workflow module which share a name. The scope of such a name is the module, and the processes
inside it are meant to share.

### And the name a module deployed years ago

A message name lives in the model. So when you remove a name from your models, it is still there in
the versions the BPMS holds, and only those models record it. A job type of such a version is not
even asleep. It is live as long as workflows run on that version. VanillaBP checks whether you still
serve the older versions a BPMS holds. For that it reads those models anyway, so it also reads their
names and compares them with what your modules declare today. If a held version of the same module
still uses the name, that is your own model carried forward, and VanillaBP stays quiet. If a held
version of ANOTHER module carries a name which your current deployment uses, VanillaBP warns. The
warning says how many workflows still run on that version, because that decides how urgent it is.

Nobody can change a model the BPMS already holds. So the way out is on the side which is being
deployed: rename there, or scope the modules apart. And there is one thing this check cannot see. A
workflow module which your application no longer deploys at all is not asked about. So the names of
its held versions stay invisible.

### Changing the mode later is a BPMS migration

Switching a running application from `by-adapter` to `use-prefix` is not a change of configuration.
The identifiers the BPMS knows would change, and workflows started earlier would no longer be found.
Use VanillaBP's [BPMS migration](BPMS-migration#leaving-tenants-behind) instead, with a second
adapter id which differs only in this setting.

## Where VanillaBP looks for BPMN files

VanillaBP reads the BPMN files of a workflow module from a *resources location*. Normally this needs no configuration, because it follows a convention which comes from the classpath. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#8-what-a-convention-can-derive-is-not-configured-and-what-is-wrong-is-said-at-startup)

| Situation | BPMN location |
|---|---|
| several workflow modules, or a single one shipped as its own artifact | `classpath*:<workflow-module-id>/processes/<adapter-id>` |
| exactly one workflow module, declared by the application's MAIN artifact | `classpath*:<workflow-module-id>/processes/<adapter-id>`, and `classpath*:processes/<adapter-id>` if the first holds nothing |

The second row names two locations for one reason. Think of a workflow module which is tested inside ITS OWN Maven module. In that test it is the main artifact, but its files are where the packaged application needs them: below the module ID. VanillaBP searches both, the module's own location first. The first one which holds BPMN files wins, so a process is never deployed twice. The module's [configuration files](#configuration) follow the same rule.

The main artifact is the JAR or directory your application class comes from, and the file `META-INF/workflow-module` has to be part of it. In Spring Boot it is recognised the same way with `mvn spring-boot:run`, with `java -jar` of the repackaged JAR, and with that JAR unpacked. In the repackaged JAR the classes are below `BOOT-INF/classes/`, but `META-INF/workflow-module` stays at the top. Both still count as one artifact. Quarkus decides it while the application is built, so a `fast-jar` and an `uber-jar` behave like `mvn quarkus:dev`.

The location depends on the adapter on purpose. BPMN models usually carry attributes which are specific to one BPMS. One directory per adapter lets you do a later [BPMS migration](BPMS-migration) (both BPMS running side by side) without touching the files. The directory carries the adapter ID, not the type. So during a migration, `processes/camunda7` and `processes/camunda8` (or `processes/old-bpms` and `processes/new-bpms`) sit next to each other.

To leave the convention, you set one property. VanillaBP reads it in this order:

1. `vanillabp.workflow-modules.<workflow-module-id>.adapters.<adapter-id>.resources-location`: a location for exactly that module and adapter (BPMN specific to one BPMS),
1. `vanillabp.adapters.<adapter-id>.resources-location`: one location for that adapter, no matter which module a process belongs to,
1. `vanillabp.resources-location`: one location for BPMN which is not specific to any BPMS,
1. the convention above.

The key belongs to the [four levels](Spring-Boot-integration#configure-the-adapters) at which you can write an adapter setting, but only these two are read. VanillaBP finds the files before it knows which process or which task is in them. So a location written at a workflow or at a task could never be reached.

If a location contains no BPMN file, the boot goes on, because the module may deliver its BPMN later. A warning names the locations which were searched and the property which overrides them. If NONE of the adapters of a workflow module found files for it, VanillaBP reports an error. Nothing of that module can run, and otherwise the failure would come much later, from the BPMS, as an unknown process. If the convention chose the locations, that message also says whether the module was seen as the application's own artifact. So you know whether `classpath*:processes/<adapter-id>` was searched.

### Decision tables travel with the processes calling them

A `.dmn` file at the same location is deployed with the module, to the same BPMS, in the same deployment. So a business rule task of your model finds its decision: the boot which deployed the process deployed the decision as well. Nothing has to be deployed by hand or by a second mechanism.

A decision does what DMN says: it reads process variables and writes new ones. Reading the result back is nothing new either. A service task after the business rule task receives it like any other variable, through a `@TaskParam` parameter of the `@WorkflowTask` method. What the workflow has to remember about it, your handler writes into the [workflow aggregate](Workflow-aggregates). If the decision only steers the model, a gateway reads the variable directly, and no Java code is involved at all.

A decision table on its own is not deployed. A module without an executable BPMN process is skipped completely, its decision tables included, and the boot says so. A decision belongs to the processes which call it.

Prefixing renames your decisions as well. Suppose the module is scoped by [prefixes](#how-name-clashes-are-avoided) and not by an isolation of the BPMS. Then the decision ids of your files are rewritten like the process ids, and the reference in the business rule task is rewritten with them. What breaks under that mode is a business rule task which points at a decision this module does NOT deploy, for example one deployed by hand or owned by another application. The reference is rewritten, but the decision in the BPMS is not. Deploy the decision with the module, or scope the module by tenant (`by-adapter`, the default), where nothing is rewritten.

Which attributes a business rule task carries depends on the BPMS. So the adapter's wiki says how to model one: [Camunda 7](https://github.com/vanillabp/camunda7-adapter/wiki), [Camunda 8](https://github.com/vanillabp/camunda8-adapter/wiki).

## Configuration

Application platforms such as Spring Boot or Quarkus keep their configuration in property files such as `application.yaml`. Some properties are the same in all environments, others are specific to one (local, development, production). A runtime *profile* selects the active configuration, for instance with `java -Dspring.profiles.active=prod`. Profile-specific files such as `application-prod.yaml` add to the common ones or override them.

A workflow module is an encapsulated application for one use case. So configuration which only that module uses should stay inside it. Otherwise the configuration of a use case is spread across Maven or Gradle modules and becomes hard to understand and maintain.

VanillaBP platform integrations extend the configuration mechanism of the platform. They also load property files which the workflow module ships. Such a file is named after the workflow module ID instead of `application`. Profiles work as usual. Examples:

- `loan-approval.properties`
- `loan-approval-prod.properties`
- `loan-approval.yaml`
- `loan-approval-prod.yaml`

Every property which only the *loan approval* workflow module needs belongs in one of these files. Some properties are built from a common one, for instance a URL whose hostname differs per environment. You build those by substitution:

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

A workflow module file carries defaults. Everything the application configures wins over it, no matter which file the application uses. That is why the substitution above works in both directions. The module reads a value the application set, and the application overrides a value the module shipped. From strongest to weakest:

1. system properties
1. environment variables
1. the configuration of the application, wherever it is (its classpath, a file next to the runner, an imported location)
1. `loan-approval-prod.yaml` / `loan-approval-prod.properties`
1. `loan-approval.yaml` / `loan-approval.properties`

Only the module's own profile-specific file beats its plain one. Both platforms handle this the same way. The exact order of the files *within* one of these groups is up to each platform, and each platform page writes it out: [Spring Boot](Workflow-modules-in-Spring-Boot#priority), [Quarkus](Workflow-modules-in-Quarkus#priority).

How properties are loaded, and the conventions for it, depend on the platform. So the pages below give the details.

### The levels a setting is written at

Many settings are not written once for the whole application. You can write the same key again for a workflow module, for a single workflow and for a single task. The most specific place which writes it counts. Whatever a level does not say stays as the level above says it, key by key. So a workflow changes one value and keeps the rest. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#7-an-adapter-setting-is-resolved-from-the-most-specific-place-which-sets-it)

A setting of a BPMS adapter names that adapter at every level. From the most specific place to the most general one:

1. `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.tasks.<task-definition>.adapters.<adapter-id>.<key>`
1. `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.adapters.<adapter-id>.<key>`
1. `vanillabp.workflow-modules.<workflow-module-id>.adapters.<adapter-id>.<key>`
1. `vanillabp.adapters.<adapter-id>.<key>`

The setting which decides whether a [repeated delivery](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again) runs your handler again knows all four levels. Here it is switched off for the whole BPMS, and switched back on for the one task you do not want to run twice:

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

A setting which is not about a BPMS has the same levels, without the adapter in the path. How long a task may stay open is one of them, `vanillabp.delivery.max-task-age`. A workflow module, a workflow and a single task may each set it differently: [an open task and how old it is](Workflow-tasks#an-open-task-and-how-old-it-is).

`vanillabp.prioritized-adapters` is the list which says [which BPMS serves a workflow](BPMS-migration). It is also written without an adapter in the path. The application, a workflow module and a workflow may each name a list, and the most specific one which names anything counts. A list replaces the list above it and does not add to it. So a workflow which names one adapter has only that one, whatever its module says. A level which names nothing leaves the list above it alone. So an empty list is how a level stays out of the decision. There is no level below the workflow, because a workflow runs in one BPMS, and its tasks cannot each pick another one.

Not every setting knows every level. A level which a setting does not know is handled in one of two ways. If the setting simply does not read that level, this costs nothing: the line stands in your configuration and nothing happens. If the setting forbids that level, the startup ends. The message names the place where the line stands and the key it belongs under. Everything else a start noticed about your configuration is in one block at its end: [what a start says about itself](Observability#what-a-start-says-about-itself).

Four settings end at the workflow and forbid the levels below it. These are `outfaded-versions` and `outfaded-versions-in-use`, the [versions of a process](Workflow-tasks#versions-of-a-process) which this application does not serve any more, and `name-clash-avoidance` together with `prefix-task-definitions-per-process`. A BPMS counts versions and names per process. So the tasks inside a process have no versions or names of their own to fade out or keep apart. A line written at a task ends the startup. The message names every misplaced line at once, and the key each one belongs under.

`resources-location` stops one level higher still and forbids the levels below. It is read for a workflow module and for an adapter and nowhere else. VanillaBP reads the BPMN files before it knows which process or which task is in them, see [where VanillaBP looks for BPMN files](#where-vanillabp-looks-for-bpmn-files). A line written at a workflow or at a task ends the startup, and the message names the two keys where the location belongs.

`allow-full-sync-with-bpms` forbids the other way round. It is the permission to share a whole [workflow aggregate](Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms) with the BPMS, and it belongs at the workflow. The same line at a workflow module, in an adapter section or at the application ends the startup. Taken from a higher level, it would also cover the workflow which somebody adds to that module next week. And nobody looked at that workflow.

`accept-expressions-in-the-model` is the opposite case. It says that somebody looked at the expressions of a model and meant them, so the start stops [naming them](Workflow-aggregates#what-the-start-says-about-your-expressions). It lets nothing leave the application and changes no behavior. So a team may decide it for the whole application as easily as for one process. It is read at three levels without an adapter in the path, and the most specific one wins:

1. `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.accept-expressions-in-the-model`
1. `vanillabp.workflow-modules.<workflow-module-id>.accept-expressions-in-the-model`
1. `vanillabp.accept-expressions-in-the-model`

Here it is accepted for a whole workflow module, but still named for the one process you want to clean up:

```yaml
vanillabp:
  workflow-modules:
    loan-approval:
      accept-expressions-in-the-model: true
      workflows:
        LoanApproval:
          accept-expressions-in-the-model: false
```

Where no level says anything, nothing is accepted.

`concurrent-branches-reviewed` is read at the workflow and nowhere else. It says that somebody looked at the branches of that model which run at the same time, and made sure that they cannot overwrite each other in the workflow aggregate. Then the start stops [warning about two writers](Workflow-aggregates#what-vanillabp-does). Like `allow-full-sync-with-bpms`, a review covers the model somebody looked at. Written at the workflow module, it would also cover the workflow somebody adds next week. A line at another level is not read, so the warning stays there.

```yaml
vanillabp:
  workflow-modules:
    loan-approval:
      workflows:
        LoanApproval:
          concurrent-branches-reviewed: true
```

Two settings of the delivery section forbid the levels below them, each for its own reason. `vanillabp.delivery.retention` is read for the whole application. One cleanup per store deletes records by age across the whole table. It asks for one period before it knows whose records are involved. So a period per workflow module would promise something no store could keep. `vanillabp.delivery.release-on-workflow-end` stops at the workflow module. It decides about a listener which your BPMS attaches to a whole deployed process, and a process is deployed for its module, not for one workflow or one task. If you write either of them lower, the startup ends. The message names every misplaced line and the key it belongs under.

`message-time-to-live` takes another way. It names no adapter, because it means the same on every BPMS, and it knows three levels: the workflow module, the workflow and the message, under `workflows.<bpmn-process-id>.messages.<message-name>`. A message is correlated to a workflow, not to a task, so the message takes the place of the task. There is no value for the whole application, because how long a message may wait depends on the business of the module's workflows: [a message which comes before the workflow waits for it](Message-correlation#a-message-which-comes-before-the-workflow-waits-for-it). A line written for the whole application, below `adapters.<adapter-id>` or at a task ends the startup, and the message names the three keys where it belongs.

`implemented-externally` says that something else serves a task. It knows all eight places: each of the four levels, with and without an adapter in the path. Written above the task, it covers only the tasks without a method. A task with a method keeps it: [a task something else serves](Workflow-tasks#a-task-something-else-serves).

So the levels a setting knows are written where that setting itself is described, on this wiki or in [your adapter's wiki](BPMS-adapters). Look them up there for each setting, and do not count on all four.

## Platforms

Each platform page explains how to define a workflow module:

1. [Spring Boot](Workflow-modules-in-Spring-Boot)
1. [Quarkus](Workflow-modules-in-Quarkus)
