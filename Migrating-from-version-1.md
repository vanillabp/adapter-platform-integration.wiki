This page is for teams running a VanillaBP 1 application. It lists every change you have to make, with before and
after, plus the behaviors that differ even where your code does not change.

**The short version:** your business code stays. Dependencies, configuration and a handful of behaviors change.

1. [What stays as it is](#1-what-stays-as-it-is)<br>
   Everything you do not have to touch, your business code above all.
1. [Dependencies](#2-dependencies)<br>
   The runtime versions, the renamed artifacts, and why persistence needs no change.
1. [Configuration](#3-configuration)<br>
   `default-adapter` becoming an order, the module descriptor, the adapter sections, and key by key.
1. [Code changes](#4-code-changes)<br>
   The three removed overloads, `@BpmnProcess.primary()`, and the annotation to take off your workflow services.
1. [Behaviors that differ](#5-behaviors-that-differ)<br>
   What behaves differently even where your code stays as it is, and the one case in operation which
   version 1 left unexplained.
1. [Business Cockpit](#6-business-cockpit)<br>
   The renamed adapter artifacts, the moved keys, and the workflow module which quietly stops reporting.
1. [Migrate in five steps](#7-migrate-in-five-steps)<br>
   The order to do all of the above in.

## 1. What stays as it is

- **Your business code.** `@WorkflowService`, `@WorkflowTask`, `@TaskId`, `@TaskParam`, `@TaskEvent`, the
  multi-instance annotations and `ProcessService` keep their meaning. Except for the three removed overloads
  ([below](#removed-processservice-overloads)) no method changed its signature.
- **Your workflow aggregates**, their persistence and their relation to the workflow (one aggregate per workflow
  instance, no process variables).
- **Your BPMN models**, per BPMS. The wiring conventions are unchanged and Camunda 8 models even stay
  byte-identical: VanillaBP 2 injects the same `zeebe:taskListener`s and subscription correlation keys as version 1
  did, so upgrading deploys **no new process version**. An adapter may add something of its own to a model
  though, and the Business Cockpit does, see [below](#6-business-cockpit).
- **Your workflow modules** as a concept, their ids and their per-module configuration files
  (`<module-id>.yaml`/`.properties`). How a module is DECLARED changes though, see
  [the descriptor](#workflow-modules-are-declared-by-a-descriptor-file).

## 2. Dependencies

### Runtime

| | Version 1 | Version 2 |
|---|---|---|
| Java | 17 | **21** |
| Spring Boot | 3.x | **4.1** |
| Quarkus | not yet supported | **3.37** |

Spring Boot 4 modularized `spring-boot-autoconfigure`, so some Spring imports of your own code move (e.g.
`@EntityScan` from `org.springframework.boot.autoconfigure.domain` to
`org.springframework.boot.persistence.autoconfigure`, and the test slices need explicit dependencies). That is
Spring's change, not VanillaBP's. Follow Spring Boot's own migration guide for it.

### Artifacts

The adapter artifacts were renamed (`<bpms>-spring-boot-adapter` → `<bpms>-adapter-spring-boot`) and a Quarkus
artifact exists for every adapter now:

```xml
<!-- before (Spring Boot, Camunda 7) -->
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-spring-boot-adapter</artifactId>
  <version>1.x.x</version>
</dependency>

<!-- after -->
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-adapter-spring-boot</artifactId>
  <version>2.0.0</version>
</dependency>
```

| BPMS | Spring Boot | Quarkus |
|---|---|---|
| Camunda 7 | `org.camunda.community.vanillabp:camunda7-adapter-spring-boot` | `org.camunda.community.vanillabp:camunda7-adapter-quarkus` |
| Camunda 8 | `org.camunda.community.vanillabp:camunda8-adapter-spring-boot` | `org.camunda.community.vanillabp:camunda8-adapter-quarkus` |

On **Spring Boot** the adapter pulls the platform integration in transitively, so one dependency is enough. On
**Quarkus** both VanillaBP and the adapter are Quarkus extensions, so both are explicit dependencies (see
[Quarkus integration](Quarkus-integration)).

Application modules that must not depend on a specific BPMS use the support modules
`io.vanillabp:vanillabp-spring-boot-support` / `io.vanillabp:vanillabp-quarkus-support`. They carry the VanillaBP
APIs such a module needs to compile and no API of any BPMS, and they bring the
[integration SPI](Integration-SPI) (`io.vanillabp:vanillabp-integration-spi`) along transitively: the interfaces your
application may implement where VanillaBP needs something only your application knows, aggregate persistence
above all.

### Persistence needs no dependency change

Version 1 persisted workflow aggregates through Spring Data, JPA or MongoDB, and a repository for the aggregate had
to exist. Version 2 does both out of the box, so nothing changes here. On Quarkus the built-in support is wider than
it was: an aggregate managed by a Panache repository, written as a Panache active record (JPA or MongoDB) or managed
by a Spring Data repository is persisted by VanillaBP itself.

A persistence of your own is new in version 2. Its SPI, `io.vanillabp.integration.spi.AggregatePersistenceAware`,
did not exist in version 1, so nothing to migrate: it becomes interesting only once you want custom persistence.

## 3. Configuration

### `default-adapter` becomes `prioritized-adapters`

Version 1 named *the* adapter of a module; version 2 names an ORDER of adapters, because several BPMS may serve one
application (that is what makes [BPMS migration](BPMS-migration) a configuration change). The key exists at the same
three levels as before:

```yaml
# before
vanillabp:
  default-adapter: camunda7
  workflow-modules:
    ride:
      default-adapter: camunda7
      workflows:
        RideProcess:
          default-adapter: camunda7

# after
vanillabp:
  prioritized-adapters:
    - camunda7
  workflow-modules:
    ride:
      prioritized-adapters:
        - camunda7
      workflows:
        RideProcess:
          prioritized-adapters:
            - camunda7
```

The **first** entry starts new workflows; the others are asked for workflows started earlier. The most specific
non-empty value wins as a whole: a workflow's list replaces the module's, it does not merge with it. That is
unlike every other setting, and it is why a list you wrote in version 1 has to be read again here. The general
rule is [the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at).

### Workflow modules are declared by a descriptor file

Version 1 knew three ways to name a workflow module: `spring.application.name` (single-module applications), the
name of the module's configuration file, or a static bean method declaring the id together with the module's
properties class.

```java
// version 1
@Bean
public static WorkflowModuleProperties ModuleProperties() {

    return new WorkflowModuleProperties(
            LoanApprovalProperties.class,
            LoanApprovalProperties.WORKFLOW_MODULE_ID);

}
```

Version 2 wants the id stated explicitly and in one place, so that a module travels with its own artifact and is
found on both platforms the same way: add a text file **`META-INF/workflow-module`** whose content is the module id.

```
src/main/resources/META-INF/workflow-module      # content: loan-approval
```

One file per workflow module. In a multi-module project it goes into the artifact implementing that use case
(details per platform: [Spring Boot](Workflow-modules-in-Spring-Boot), [Quarkus](Workflow-modules-in-Quarkus)).
An application without any descriptor is treated as one single *global* module, so the file is what turns a
use case into a module of its own.

Then delete the bean method: `WorkflowModuleProperties` no longer exists, so a project keeping it does not compile.
The properties class it named stays as it is, because binding a module's own configuration has not changed.

Keep the ids you had: they name BPMS tenants and resource directories, and changing one detaches the running
workflows of that module from their configuration.

### A workflow module's own files are still defaults

Unchanged from version 1: a file named after the workflow module (`loan-approval.yaml`,
`loan-approval-prod.properties`) carries defaults, and everything the application configures wins over it. Version 1 reached that through a `PropertySourcesPlaceholderConfigurer`
resolving against the environment first; Version 2 reaches it by putting the module's property sources below
everything else, and Quarkus does the same with ordinals. Both platforms answer it the same way now
([the order](Workflow-modules#configuration)).

What Version 2 did add: these values are proper configuration properties. Version 1 kept them out of the
environment, so `${...}` and `@Value` could see them but `Environment#getProperty` and `@ConfigurationProperties`
could not. Now they can, so a workflow module can be bound to a `@ConfigurationProperties` class of its own.

### Adapter settings move to `vanillabp.adapters.<id>.*`

In version 1 an adapter's settings lived per workflow module
(`vanillabp.workflow-modules.<m>.adapters.<adapter>.*`) and its *connection* was configured by the BPMS' own Spring
integration (`camunda.bpm.*` for Camunda 7, the Camunda Spring SDK's `camunda.client.*`/`zeebe.client.*` for
Camunda 8). In version 2 an **adapter id names one BPMS instance**, and everything that instance needs lives in its
own section. VanillaBP owns it, and no BPMS-specific Spring configuration is involved:

```yaml
# before (Camunda 8, connection via the Camunda Spring SDK)
camunda:
  client:
    mode: self-managed
    zeebe:
      grpc-address: http://localhost:26500
vanillabp:
  default-adapter: camunda8
  workflow-modules:
    ride:
      adapters:
        camunda8:
          task-timeout: PT5M

# after
vanillabp:
  prioritized-adapters:
    - camunda8
  adapters:
    camunda8:                 # the id; 'type' may be omitted because the id IS the type
      mode: self-managed
      rest-address: http://localhost:8080
      job-timeout: PT5M       # adapter-wide default, overridable per module/workflow/task
```

An id that is **not** an adapter type needs `vanillabp.adapters.<id>.type`, which is how two instances of the same
BPMS are told apart:

```yaml
vanillabp:
  prioritized-adapters:
    - saas          # new workflows start here
    - onprem        # existing workflows may still live here
  adapters:
    saas:
      type: camunda8
      mode: saas
      cluster-id: ...
    onprem:
      type: camunda8
      rest-address: http://camunda.internal:8080
```

The exact keys are the adapter's business, see the adapter wikis:
[Camunda 7](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration),
[Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration).

### Key by key

| Version 1 | Version 2 | Note |
|---|---|---|
| `vanillabp.default-adapter` | `vanillabp.prioritized-adapters` | a list now, at all three levels |
| `vanillabp.workflow-modules.<m>.default-adapter` | `vanillabp.workflow-modules.<m>.prioritized-adapters` | |
| `…workflows.<w>.default-adapter` | `…workflows.<w>.prioritized-adapters` | |
| `vanillabp.workflow-modules.<m>.adapters.<id>.resources-location` | unchanged, but **optional** | derived as `classpath*:<module>/processes/<adapter>` (see [Workflow modules](Workflow-modules#where-vanillabp-looks-for-bpmn-files)) |
| `camunda.bpm.*` (Camunda 7 engine) | `vanillabp.adapters.<id>.*` | the adapter runs the plain engine itself, so the Camunda Spring Boot starter is gone: `database-schema-update`, `history-time-to-live`, `data-source-name`, `table-prefix` (which needs [a schema you brought](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration#one-datasource-two-engines), because Camunda does not create prefixed tables) |
| `camunda.client.*` / `zeebe.client.*` (Camunda 8) | `vanillabp.adapters.<id>.*` | `mode`, `rest-address`, `grpc-address`, `prefer-rest-over-grpc`, `tenant-id`, `cluster-id`, `region`, `client-id`, `client-secret` |
| `…adapters.camunda8.task-timeout` | `job-timeout` | configurable at adapter, workflow-module, workflow and task level |
| `…adapters.camunda7.use-bpmn-async-definitions` | — | not configurable any more: the adapter forces `asyncBefore`/`asyncAfter` onto service-like tasks at parse time, so every task runs in its own transaction ([Camunda 7 configuration](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration)) |
| `…adapters.<bpms>.tenant-id` | `vanillabp.adapters.<id>.tenant-id` | the tenant belongs to the BPMS INSTANCE now, not to the workflow module. It only NAMES the tenant; without it the workflow module id is used, exactly as in version 1 |
| `…adapters.<bpms>.use-tenants: false` | `vanillabp.adapters.<id>.name-clash-avoidance: none` | one concept replaces it, see below |
| `…adapters.camunda8.task-id-as-hex-string` | — | **not a property to move but data to migrate.** The ids your application stored while this was on have to be converted, and the adapter says so where one turns up ([the step](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/UPGRADE.md#a-task-id-is-decimal-and-version-1s-hexadecimal-ids-are-data-to-migrate), [why](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#12-a-task-id-is-decimal-and-version-1s-hexadecimal-ids-are-a-data-migration)) |
| `vanillabp.allow-connectors` | `vanillabp.adapters.<id>.allow-connectors` | the key moved under the ADAPTER, because connectors are a Camunda 8 concept and no other BPMS has anything to do with the marker in the model. The three levels are the ones you had, adapter, workflow module and workflow, and the default is still `false`. What changed: a more specific level may now switch it OFF as well as on, where version 1's booleans could only ever switch it on; a user task built from an element template stays wired, so it needs a `@WorkflowTask` method where version 1 passed it over; and every boot of a workflow module which allows connectors writes a warning naming the elements it handed over and what they cost, which no key silences ([Camunda 8 configuration](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#the-bpmn-model-for-camunda-8)) |
| `…adapters.camunda8.retry-backoff` | `vanillabp.adapters.<id>.retry-backoff` | the same thing it was, the backoff of a failed job, and resolvable per workflow module, workflow and task as before. One difference, see [Behaviors that differ](#5-behaviors-that-differ): it has a default now. The `retryBackoff` task header of your model is read as before ([Camunda 8 configuration](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#a-backoff-the-model-brings)) |
| `vanillabp.resilience.*` | removed | never consumed. Retry settings return per adapter with their first consumer, which is the row above |

### Keeping workflow modules apart: choose a mode

Version 1 isolated a workflow module by a BPMS tenant and let you switch that off per module (`use-tenants`).
Version 2 makes it one explicit setting with three values:

```yaml
vanillabp:
  adapters:
    camunda7:
      name-clash-avoidance: by-adapter   # tenant per workflow module (version 1's behavior)
      # name-clash-avoidance: use-prefix # no tenant, VanillaBP prefixes the identifiers
      # name-clash-avoidance: none       # nothing is scoped (the old 'use-tenants: false')
```

If you configure nothing, `by-adapter` applies - version 1's behavior on both Camunda adapters, so an application
upgraded from version 1 keeps its tenants without configuring anything.

**Your adapter id, and why it is worth a thought now.** Version 1 had one adapter and its id was its type, and
version 2 keeps that: a section named `camunda7` or `camunda8` needs no `type`. Keep it while one BPMS is all you
run. The moment a second one joins - another cluster, another cluster version, SaaS next to on-premises - both need
names of their own, and the old one cannot be renamed into something speaking: VanillaBP persists the adapter id to
know what belongs to which BPMS, so a rename is a new adapter next to workflows nothing serves any more. What that
costs in detail, and how a BPMS is changed instead, is on
[naming adapter ids, and never renaming them](BPMS-migration#naming-adapter-ids-and-never-renaming-them). Where you choose `none` instead, the adapter
logs a WARN per workflow module naming the alternatives, and `accept-unscoped-identifiers: true` puts the decision on
record.

Two settings that used to fit together now contradict each other, and the boot says so: a `tenant-id` without any
level using `by-adapter` fails, because the deployment would ignore the configured name. Where `by-adapter` does
apply, Camunda 8 additionally asks the cluster whether the tenant can be used at all before deploying.

Read [how name clashes are avoided](Workflow-modules#how-name-clashes-are-avoided) before switching to
`use-prefix`: it changes the identifiers the BPMS sees, so it is a
[migration](BPMS-migration#leaving-tenants-behind), not a property change. Two notes for upgraders:

- **Camunda 7 users:** nothing to do. Version 1 deployed every workflow module into a tenant named after it, and
  `by-adapter` is the default, so the identifiers the engine answers by stay what they were and the workflows you
  started in version 1 are found through their tenants. If you ran with `use-tenants: false`, set `none` - and if you
  forget, the adapter counts the workflows your configuration will not reach and says so at every start, because the
  deployment itself succeeds either way.
- **Camunda 8 users:** nothing to do either, as long as your cluster has multi-tenancy enabled and knows the tenants:
  version 1's `use-tenants` was on and the tenant defaulted to the workflow module id, which is exactly what
  `by-adapter` deploys. Two cases need one line: a cluster WITHOUT multi-tenancy rejects a tenant id, and an
  application which ran with `use-tenants: false` keeps that scoping with
  `vanillabp.adapters.<id>.name-clash-avoidance: none`. The startup message names both ways out where the cluster
  refuses.

### What you may now delete

An application with **one adapter dependency and one workflow module needs no `vanillabp.*` property at all**: the
classpath is the configuration. Adapter section, module section and `resources-location` are all derived; only what
the BPMS itself needs (e.g. a cluster address) remains. Everything you configured explicitly keeps working.

**Two Camunda 8 tables, if you come from 1.6.3 or earlier.** `CAMUNDA8_DEPLOYMENTS` and `CAMUNDA8_RESOURCES` are
read by nothing after the upgrade and are the one thing worth dropping by hand
([the step](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/UPGRADE.md#two-tables-of-version-1-can-be-dropped-by-hand)).

### A new section for remote BPMS: the outbox

An adapter whose BPMS is remote cannot take part in your local transaction, so it starts workflows in two phases
through a transaction outbox. Coming from version 1 that is the Camunda 8 adapter. The outbox works out of the box
and is tunable via `vanillabp.outbox.*`. Read
[what it guarantees](Spring-Boot-integration#what-the-outbox-guarantees) before going to production: monitoring
blocked entries is an operations duty.

Four tables come with it, in the database your workflow aggregates live in: the outbox store, the payloads of the
calls which carry one, the log of processed task deliveries which keeps a redelivered task from running your
handler twice, and the claim which says which node removes the old rows tonight. VanillaBP creates all four at
startup, so an application which lets it do that has nothing to prepare. An application whose schema is a reviewed
artifact applied by its deployment pipeline sets `vanillabp.outbox.create-schema: false` - one switch for all four - and
applies the statements itself: they ship as the artifact `io.vanillabp:vanillabp-schema`, which holds a Liquibase
changelog and generated Flyway scripts per database and pulls no runtime with it. With the switch off VanillaBP checks
at startup that the tables are there and
ends the boot naming the one which is missing, instead of failing at the first workflow start (details per platform:
[Spring Boot](Spring-Boot-integration#creating-the-tables-with-liquibase-or-flyway),
[Quarkus](Quarkus-integration#creating-the-tables-with-liquibase-or-flyway)).

Forgetting it is not something you find out in production. Where the first adapter in the priority list needs a
two-phase commit and no outbox store can be resolved, the application does not boot and the message names what to
add; the transaction it would ride in is checked at the same moment. Camunda 7 is included, which is new, and so is
the outbox itself: version 1 had none. On Camunda 8 a listener completed the job after your transaction had
committed, so nothing about that call was written down. Version 1 left no table of two-phase calls behind, so there
is nothing to drain or carry over.

## 4. Code changes

### Removed `ProcessService` overloads

The overloads taking a message **object** (whose class simple name became the message name) are gone. Message
content never travels to the BPMS, so an object serving only as a name carrier earned no API:

```java
// before
processService.correlateMessage(ride, rideConfirmation);
processService.correlateMessage(ride, rideConfirmation, correlationId);
processService.startWorkflowByMessage(ride, rideRequested);

// after — name the message explicitly (formerly message.getClass().getSimpleName())
processService.correlateMessage(ride, "RideConfirmation");
processService.correlateMessage(ride, "RideConfirmation", correlationId);
processService.startWorkflowByMessage(ride, "RideRequested");
```

Incorporate the message's data into the aggregate before correlating. As before, the aggregate is the single source
of truth.

### `@BpmnProcess.primary()` is gone

Whether a process is the primary one follows from where it is declared: `bpmnProcess` is primary,
`secondaryBpmnProcesses` are not.

```java
// before
@WorkflowService(workflowAggregateClass = Ride.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "RideProcess", primary = true),
    secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "RideCancellation", primary = false))
// after
@WorkflowService(workflowAggregateClass = Ride.class,
    bpmnProcess = @BpmnProcess(bpmnProcessId = "RideProcess"),
    secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "RideCancellation"))
```

Note that `secondaryBpmnProcesses` is **honored now** (the version-1 platform integration ignored it): every declared
BPMN process is wired for task processing. Secondary entries must name an explicit `bpmnProcessId`.

A version-1 application which spread the processes of one workflow aggregate over several classes, each with its own
`bpmnProcess`, has to move them together: one class declares the process `startWorkflow` starts, the others belong
into its `secondaryBpmnProcesses`. Handlers may still live in separate classes as long as each of them declares that
same `bpmnProcess`. Version 2 says so while starting (Quarkus: while building) instead of picking one of the
processes by the order classes were found in.

A BPMN process also belongs to exactly one workflow aggregate. Where two classes of different aggregates named the
same `bpmnProcess`, version 1 logged a warning and kept the class it found first. Version 2 stops the start
(Quarkus: the build), and so it does where one of the classes lists the process in `secondaryBpmnProcesses`. The
message names both classes and both aggregates. Decide what the process is. If it is a workflow of its own, only
classes of its aggregate declare it. A call activity may still call it, and then the mappings of the call activity
in your BPMS set up the data the called workflow gets. Two workflows are usually better started and synchronised
by messages. If it is a step of another workflow, only the class of that workflow lists it in
`secondaryBpmnProcesses`. See
[Workflow tasks](Workflow-tasks#a-process-belongs-to-one-workflow-aggregate).

### Remove `@Transactional` from workflow services

Version 1 asked you to write `@Transactional(noRollbackFor = TaskException.class)` on workflow services. VanillaBP 2
manages the transaction around a `@WorkflowTask` method itself (load aggregate, invoke, save), **including** that
contract: a `TaskException` commits the aggregate changes and completes the task with a BPMN error.

```java
// before
@Service
@WorkflowService(workflowAggregateClass = Ride.class, ...)
@Transactional(noRollbackFor = TaskException.class)
public class RideService { ... }

// after — no transaction annotation of your own
@Service
@WorkflowService(workflowAggregateClass = Ride.class, ...)
public class RideService { ... }
```

Your own transaction boundary around a handler may change the rollback semantics, which is why it has to go. Code
CALLING `ProcessService` still needs a transaction: `startWorkflow`, `completeTask`, `cancelTask`,
`completeUserTask`, `cancelUserTask` and `correlateMessage` require an active one (the read-only viewer methods do
not).

**Keeping the version-1 annotation is valid too.** The startup check accepts a rollback rule that excludes
`TaskException`, so the version-1 line `@Transactional(noRollbackFor = TaskException.class)` boots and behaves as
before. What fails the boot is an annotation joining VanillaBP's transaction WITHOUT such a rule, because a
`TaskException` would then discard the aggregate changes instead of committing them. The check also reports an
annotation inherited from a superclass or an interface and one hidden inside a custom annotation of yours. If the
annotation sits on a bean the handler CALLS, no startup check can see it and the task fails at runtime with a message
naming the workflow, the task and the same two remedies. See
[Workflow tasks](Workflow-tasks#your-own-transaction-annotation-breaks-this-contract).

**Check first whether the class is also your business service.** Small applications often keep everything in one
class: the `@WorkflowTask` methods and the business methods your API calls sit side by side. Deleting the annotation
there takes the transaction away from the business methods as well, and they still need one - VanillaBP wraps
`@WorkflowTask` methods only, and every call into `ProcessService` requires an active transaction, so a
`startWorkflow` from an endpoint fails once the annotation is gone. Nothing reports this: the application starts,
the workflows the BPMS drives keep working, and only the paths entered from your API break. Either split the class
(the `@WorkflowTask` methods into a class of their own, which is what the
[blueprints](https://github.com/vanillabp-blueprints) do) or keep
`@Transactional(noRollbackFor = TaskException.class)` on the combined class, which the startup check accepts.
Deleting the annotation while leaving the class combined is the one option that is wrong.

A `javax.transaction.Transactional` carried over from Spring Boot 2 is honored by neither Spring Framework 7 nor
Quarkus 3. It does not break the contract, it simply does nothing, and VanillaBP warns about it at startup so the
transaction boundary you believe in does not stay imaginary.

### Hand-written `ProcessService` implementations

`ProcessService` gained methods and made them `default` so this does not break again:
`getProcessDefinitions`, `getBpmnXml`, `getWorkflowHistory` and `startWorkflowByMessage(A, String)` are implemented
by a VanillaBP adapter, so test doubles keep compiling and only `getWorkflowModuleId()` stays abstract.

Custom aggregate persistence is not part of the upgrade, because version 1 had no SPI for it
([above](#persistence-needs-no-dependency-change)). Should you write an `AggregatePersistenceAware` now, note that
all its methods are `default` with guiding messages, that `loadById(Object)` is the one to implement because
VanillaBP loads aggregates itself (task processing, aggregate sync), and that an ID which does not convert
losslessly from/to `String` either names its type in `getAggregateIdType()` or returns `null` there to own the
serialized form. Remote BPMS also need `getAggregateIdName()`. Your own implementation always wins over the
built-in one.

## 5. Behaviors that differ

Nothing to change in your code, but worth knowing before you go live.

- **A workflow whose aggregate shares everything does not start.** This is the one item here which stops your
  first boot. Version 1 had no sync model and the embedded Camunda 7 engine read the aggregate live, so an
  application which never annotated anything now hands every attribute to the BPMS. Either say what the models
  need, with `@NoSyncWithBPMS` on the class and `@SyncWithBPMS` on the attributes an expression reads, or allow it
  per workflow with
  `vanillabp.workflow-modules.<module>.workflows.<process>.allow-full-sync-with-bpms: true`. The permission is not
  inherited, so it is written at every workflow it applies to
  (see [Workflow aggregates](Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)).
- **A task somebody else serves can say so.** Version 1 ended the start for every task without a `@WorkflowTask`
  method, a user task included, and version 2 does the same. New is the way out for a task you leave to a task
  list or to another worker on purpose:
  `vanillabp.workflow-modules.<module>.workflows.<process>.tasks.<element-id>.implemented-externally: true`
  (see [Workflow tasks](Workflow-tasks#a-task-something-else-serves)).
- **A process somebody else serves can say so.** Version 1 ended the start for every BPMN process no
  `@WorkflowService` declared, a process which only sits in your file included, and version 2 does the same. New
  is the way out: `vanillabp.workflow-modules.<module>.workflows.<process>.implemented-externally: true`. Such a
  process is deployed with its file and VanillaBP leaves it alone
  (see [Workflow tasks](Workflow-tasks#a-process-somebody-else-serves)).
- **An application can learn that a workflow ended.** Version 1 offered nothing for it, so applications modelled a
  service task in front of every end event. `@WorkflowEnded` replaces that
  (see [Starting workflows](Starting-workflows#when-a-workflow-ends)); the old service task keeps working, so this is
  something to simplify at leisure, not a migration step. **On Camunda 8, wait until the workflows you upgraded have
  ended** before you delete the old service task, because a workflow started under version 1 never triggers the new
  notification ([the step](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/UPGRADE.md#workflows-you-brought-with-you-end-in-silence-so-keep-the-old-service-task-for-now)).
  Camunda 7 has no such wait.
- **BPMN signals can be sent.** Version 1 had no API for it, so a signal event was only usable between two
  elements of the same model. `ProcessService.sendSignal(name)` broadcasts one now
  (see [Message correlation](Message-correlation#signals-are-not-messages)); a signal is a broadcast, so it takes
  no workflow aggregate.
- **An application can tell the BPMS that the aggregate changed.** Version 1 pushed the aggregate only at its own
  sync points, so a conditional event had nothing to react to and a gateway evaluated whatever the last task
  completion had written. `ProcessService.aggregateChanged(aggregate)` pushes on demand, and
  `aggregateChanged(aggregate, taskId)` into the scope of one task instance
  (see [Workflow aggregates](Workflow-aggregates#telling-the-bpms-that-the-aggregate-changed)). On Camunda 7 this is
  what makes conditional events usable; on Camunda 8 it locates the workflow by searching the cluster, which is
  one of the reasons that adapter requires a cluster it can search.
- **Workflows the BPMS starts on its own now get a workflow aggregate.** A timer, signal or conditional start
  event could not be used in version 1: the workflow had no aggregate, so nothing could be routed to it.
  In VanillaBP 2 a `@WorkflowStartedByBpms` method of your workflow service builds it and gives the workflow its
  id (see [Starting workflows](Starting-workflows#a-workflow-nobody-started-through-vanillabp)). Nothing changes
  for the workflows you start yourself.
- **Remote BPMS start workflows in two phases.** `startWorkflow` no longer talks to the BPMS inside your
  transaction: an outbox entry rides your transaction and the instance is created after the commit. A rolled-back
  transaction can therefore no longer leave a workflow behind. In exchange the start is visible in the BPMS a moment
  later, and it is **at-least-once**: a duplicate start is unlikely (VanillaBP probes before re-dispatching) yet not
  impossible. Camunda 7 does it that way as well now: it delivers tasks inside the engine's transaction, but every
  operation progressing a workflow runs after your commit, so it can be repeated when it loses a concurrency
  conflict. An application on Camunda 7 therefore needs a transaction outbox, which version 1 did not ask for.
- **A failed job waits ten seconds before the cluster hands it out again.** On Camunda 8, version 1 sent a
  backoff only where one was configured, so a handler failing on something which needs a moment burned its
  three retries as fast as the cluster could redeliver. `vanillabp.adapters.<id>.retry-backoff` now defaults
  to `PT10S`, still resolvable per workflow module, workflow and task, and the value your application
  configured keeps its meaning. The second way version 1 offered stays open as well: a `retryBackoff` task
  header in the BPMN model, per element, is read as before, now without the `retries` attribute version 1
  additionally demanded. Where a task is configured AND modelled, the configured value of that one task wins
  and one line says so; every level above the task loses to the model
  ([Camunda 8 configuration](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#a-backoff-the-model-brings)).
- **A repeated delivery of a task no longer runs your handler again.** Version 1 passed the at-least-once delivery
  of remote BPMS straight through, so a redelivery invoked the `@WorkflowTask` method a second time and every
  handler had to guard itself. VanillaBP 2 records what it processed and answers a repeated delivery from that
  record (see [Workflow tasks](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)). The guards in
  your handlers stay correct and still cover what a record cannot: two deliveries running at the same time, and
  everything a handler does outside its transaction.
- **A uniform error contract for `@WorkflowTask` methods** across all BPMS: a normal return completes the task, a
  `TaskException` becomes a BPMN error with the aggregate changes committed, any other exception rolls the
  transaction back and leaves retrying to the BPMS. See [Workflow tasks](Workflow-tasks).
- **Operations on existing workflows find their BPMS by asking.** `completeTask`, `cancelTask`, the user-task
  operations and `correlateMessage` probe the prioritized adapters (and remember the answer). The task operations
  usually skip that question: the record VanillaBP wrote when the task was delivered names the BPMS which handed it
  out, see [The record also says which BPMS holds the task](Workflow-tasks#the-record-also-says-which-bpms-holds-the-task). A task or workflow no
  BPMS knows raises a guiding `TaskNotFoundException` / `WorkflowNotFoundException`; one already completed makes the
  operation a warned no-op. While a BPMS is unreachable the operation fails rather than falling back to another
  BPMS, because silently starting to use the wrong BPMS would be worse.
- **Configuration defects fail at startup, not at runtime**, and the messages name the property keys to add. An
  application whose adapter section is missing still boots and tells you what to write; a genuinely inconsistent
  section fails the boot.
- **The start names the expressions in your models.** Version 1 read none of them. Version 2 warns per BPMN
  process about an expression which walks a path (`${order.shipping.express}`) or calls something
  (`${count(order.items) > 3}`), because a rename in Java breaks it. An expression which only computes
  (`${not bigItem}`) gets a notice. An expression which names one variable, as
  [Workflow aggregates](Workflow-aggregates#decoupling-bpmn-from-the-data-model) has always recommended, is not
  named. Nothing stops the start and no model has to change. Where a process is meant as it is, write
  `vanillabp.workflow-modules.<module>.workflows.<process>.accept-expressions-in-the-model: true`. The same key at
  the workflow module or at `vanillabp` covers everything below it
  (see [What the start says about your expressions](Workflow-aggregates#what-the-start-says-about-your-expressions)).
- **Process definition ids of the viewer API are namespaced** `<adapter id>#<BPMS specific id>` and opaque: pass
  them back unchanged, never parse or compose them. See [Viewing workflows](Viewing-workflows).
- **`version` does what version 1 only documented.** The attribute of `@WorkflowTask` (and now of
  `@WorkflowStartedByBpms` and `@WorkflowEnded`) exists since version 1 and was never evaluated, so every method
  served every version. VanillaBP 2 matches it against the version of the deployed process definition the BPMS
  reports, and a boundary may also name a version tag of the model
  (see [Workflow tasks](Workflow-tasks#versions-of-a-process)). Two consequences for an application which already
  carries the attribute: methods whose ranges were meant to be disjoint really are disjoint now, so a version served
  by none of them fails the delivery instead of running the first method, except for a task of the model the boot
  deploys: where none of its methods covers the version the BPMS gives that model, the boot ends
  (see [Workflow tasks](Workflow-tasks#the-version-your-start-deploys)); a BPMS which reports NO version reaches
  methods without the attribute only, so a task whose every method names versions fails the delivery there; and two
  methods wired to one task with OVERLAPPING ranges fail the boot, where version 1 accepted them. Applications without the attribute see no
  change.
- **`@SyncWithBPMS`/`@NoSyncWithBPMS` are real now** (they were documented but not shipped in version 1). Without any
  annotation EVERY adapter shares everything, Camunda 7 included: your models keep reading what they read in
  version 1, now through process variables instead of a live read into the aggregate. As soon as you annotate one
  attribute you are in charge; read
  [Workflow aggregates](Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)
  before annotating, because annotating a single attribute also decides what happens to all the others.
- **On Camunda 7 the live read of the aggregate is a fallback now, and it will be removed.** Version 1 answered
  every BPMN expression by reading the aggregate; version 2 writes the shared values as process variables and lets
  the engine resolve them. Workflows which were already running when you upgraded carry no such variables, so the
  adapter still reads the aggregate where the engine has none - logging once what it did. No version is named for
  the removal, so ask the VanillaBP team if you need a date; what you can watch is the adapter's own report, which
  says once an hour how many workflows the fallback served since the application started. That number falls on its
  own, because a workflow stops needing the fallback as soon as it reaches the next point where the adapter writes
  the shared values. Two cases the sharing rules do not cover at all, and both were legal in version 1: an
  attribute readable only as a FIELD, and an `isX()` method returning something other than `boolean`. Give those a
  getter (`getX()`, or `isX()` returning boolean) and share it. While your application starts, the Camunda 7
  adapter lists the expressions whose path stops short of a value the engine holds, naming the element, the
  segment which stops it and what this engine will do with the resulting null. That list is your migration
  backlog, and it is not the whole story: the check reads declared types, so it says nothing where a path runs
  through a `Map`, an interface or a collection without an element type, and it judges no method call, which
  leaves `${order.getTotal()}` and `${order.status.name()}` out although both stop working. Those two raise an
  incident naming the expression, so the engine tells you about them; what the check exists for is the silent
  half, above all a conditional event, which answers a condition it cannot evaluate with false and then waits for
  good.
- **On Camunda 8 your running workflows already carry their variables, and two things can spoil that.** Version 1
  handed the whole workflow aggregate to every command it sent, so an instance started under version 1 has a process
  variable for everything its JSON serialization could read, the ID attribute included, which is what version 2's
  probes look for. Two narrow cases break it, and both are in your code rather than in your configuration. If the
  aggregate's ID attribute is renamed for JSON (`@JsonProperty` on the ID), version 1 wrote the variable under the
  JSON name while version 2 looks for the name your persistence reports, and every probe for a pre-upgrade instance
  finds nothing. And where version 1 serialized a FIELD, version 2 does not: the variable keeps the last value
  version 1 wrote, forever, because version 2 only refreshes what it reads from a getter. That is a stale value
  rather than a missing one, so give such an attribute a getter and share it.
- **A message starts only the process of its own `ProcessService`.** Version 1 handed the message of
  `startWorkflowByMessage` to the BPMS, so any process with a start event for that name started. Version 2 refuses a
  message the model of the service's own process does not start, with an `IllegalArgumentException` naming the
  messages which do. Where your code started another process this way, call the `ProcessService` of that process
  instead (see [Message correlation](Message-correlation#starting-a-workflow-by-message)). An adapter which cannot
  name the messages of its model is not checked, and the start says so.
- **Camunda 8 cannot cancel a Camunda-managed user task by BPMN error** (`cancelUserTask`) on any cluster up to
  8.9, and a guiding error says so. Until the listeners of 8.10 arrive, the way to take such a task away is in your
  model ([the step](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/UPGRADE.md#cancelusertask-has-no-command-on-the-cluster-yet)).

### A user task your cockpit showed as active while a check answered 404

Camunda 8 only, and only if you have seen it: the Business Cockpit shows a user task as active, and a check about
that same task answers `404`. It was one of two things under version 1, and version 2 has neither.

The first one is the storage the question was asked of. Version 1 asked whether a user task still exists with a
`UserTaskGet`, which reads the cluster's searchable storage. An exporter writes that storage, and it runs behind the
engine. Your application, and with it the cockpit's record, learns of a task earlier than that: from the `creating`
task listener, a job the engine hands out before the task is even created. So there is a window in which the cockpit
has the task and the storage does not. Measured on 2026-09-28 against `camunda/camunda:8.8.39`,
`camunda/camunda:8.9.21` and `camunda/camunda:8.10.0-rc1`, counting from the moment that listener job arrived: the
storage answered `404` for 1667 ms, 649 ms respectively 219 ms. Under load the window is as wide as your exporter's
backlog. Version 2 asks the engine instead, with an `UpdateUserTask` which changes nothing, and in the same runs it
answered `204` after 12 ms, 21 ms respectively 13 ms.

The second one is the shape of the task, and there the `404` never goes away. A user task served by a job worker,
which is what version 1 modelled up to its release 1.6.3, has no user-task record in the cluster at all. What it has
is a job, and the id your application holds for it is that job's key. Every question asked as if it were a user task
therefore misses: in the same runs `UserTaskGet`, the empty `UpdateUserTask` and the user-task search answered
nothing but "not found" for a full minute, while the job command on the same key was accepted and the engine said it
still holds the instance. Version 2 does not serve that shape and names it while it deploys. It is the first thing
to do in [Migrate in five steps](#7-migrate-in-five-steps): change those models, and finish what is open on them
before you upgrade.

### What the upgrade costs under load

Your business code pays nothing here; the outbox does. Version 1 wrote no outbox entry and kept no record of a task
delivery, so everything below is work version 2 does around code you do not touch. It is counted in rows, in
transactions and in threads. No millisecond appears, because a time measured on one machine is read as a promise
on another.

A workflow start costs one outbox entry, written in your transaction, which still commits once. The call to the
BPMS then runs after that commit, in a transaction of its own and on a thread which is not yours. On Camunda 8 that
second transaction is new. On Camunda 7 it is not: version 1 wrote a job of its own engine inside your transaction
and the job executor carried it out afterwards, so the count is the same and what changed is the table the row goes
into and the thread which picks it up.

Answering a message is where an application on Camunda 7 pays, and so is completing or cancelling a task.
Version 1 called the embedded engine while your transaction was open, so your commit covered that work. Version 2 writes an
entry for it, which is one row and one transaction more than before. On Camunda 8 those operations left the
committing thread under version 1 and are entries now, like the start.

Every task delivery costs one record, written in the transaction of your handler. It costs no transaction of its
own, and it is what answers a repeated delivery instead of running your `@WorkflowTask` method a second time.

Your own handler is not in those numbers, and it did move. Under version 1 it ran inside the engine's job
transaction on Camunda 7 and inside the transaction your `@Transactional` opened on Camunda 8. Now it runs inside a
transaction VanillaBP opens around it, and how long it holds that transaction is still yours.

The threads are what to size. Version 1 on Camunda 7 ran its engine calls on the engine's job executor, which
Camunda's Spring Boot starter starts with three threads and grows to ten, and version 1 on Camunda 8 used the
thread which committed, so it was as wide as your request threads. Version 2 dispatches on four threads
(`vanillabp.outbox.dispatch-threads`), and which of them takes an entry follows from the workflow aggregate, so
operations of one workflow keep their order while different workflows travel at the same time. On Camunda 7 those four
threads are a second pool rather than a replacement: the engine's job executor is still there and still delivers
your tasks, while the dispatch carries the calls VanillaBP makes into the engine. An application which had raised
`camunda.bpm.job-execution.max-pool-size` because the job executor was its narrow point therefore has two numbers
to raise now, and both pools draw on the connections of the database your workflow aggregates live in.
[What VanillaBP is sized for](What-VanillaBP-is-sized-for) carries the rest of the picture.

## 6. Business Cockpit

An application which reported to the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit)
keeps its Java code: `@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, `@DetailsEvent`, the prefilled
details objects and `BusinessCockpitService` are what they were. What changes is the dependency, where the keys
live and the moment a report is sent.

### The artifacts

Version 1 shipped the cockpit's integration as adapters of the cockpit's own repository,
`io.vanillabp.businesscockpit:camunda7-spring-boot-adapter` and `camunda8-spring-boot-adapter` on top of
`adapters-commons`. They ran on Spring Boot only, and only next to VanillaBP 1's `spring-boot-support`. Version 2
makes the cockpit an adapter of its own, added next to the adapter of your BPMS. The VanillaBP core has a word
of its own for such a thing, and the [glossary](Home#glossary) puts both side by side. There is one repository
per BPMS and a variant per platform, all of them below the same group `io.vanillabp.businesscockpit`:

| BPMS | Spring Boot artifact | Quarkus extension | Documentation |
|---|---|---|---|
| Camunda 7 | `businesscockpit-camunda7-adapter-spring-boot` | `businesscockpit-camunda7-adapter-quarkus` | [Wiki](https://github.com/vanillabp/businesscockpit-camunda7-adapter/wiki) |
| Camunda 8 | `businesscockpit-camunda8-adapter-spring-boot` | `businesscockpit-camunda8-adapter-quarkus` | [Wiki](https://github.com/vanillabp/businesscockpit-camunda8-adapter/wiki) |
| Process-Engine-API | `businesscockpit-process-engine-api-adapter-spring-boot` | `businesscockpit-process-engine-api-adapter-quarkus` | [Wiki](https://github.com/vanillabp/businesscockpit-process-engine-api-adapter/wiki) |

The Camunda 8 artifact is released once per Camunda 8 minor, so its version names the line it was built against,
`0.x.y-8.9`. The Process-Engine-API half has no version-1 predecessor; what that engine is able to tell the
cockpit today, and what it is not, stands on its wiki. On Quarkus the platform-neutral half is a Quarkus
extension of its own and is added next to the BPMS one, which the wikis show.

### The configuration stays where it is

The Business Cockpit reads the keys it read in version 1, in the places it read them:
`vanillabp.cockpit.*` for the whole application, `vanillabp.workflow-modules.<id>.cockpit.*` for a
workflow module, and `vanillabp.workflow-modules.<id>.workflows.<process>.cockpit.*` with its
`user-tasks.<task>.cockpit.*` for the two levels below it. An application upgrades by changing a
dependency, and what the cockpit became inside is nothing its configuration has to know about. The
keys which are gone, and the reason for each of them, are on the *Configuration* page of the wiki of
your BPMS ([Camunda 7](https://github.com/vanillabp/businesscockpit-camunda7-adapter/wiki/Configuration),
[Camunda 8](https://github.com/vanillabp/businesscockpit-camunda8-adapter/wiki/Configuration),
[Process-Engine-API](https://github.com/vanillabp/businesscockpit-process-engine-api-adapter/wiki/Configuration)).

VanillaBP itself declares nothing below `vanillabp.cockpit`. The cockpit binds that part of the tree
itself, which is the same overlay a BPMS adapter uses for keys of its own, so a key which is neither
VanillaBP's nor the cockpit's still ends a Quarkus startup rather than being swallowed.

A key which is gone does nothing on Spring Boot where it is left standing, and on Quarkus it ends the
build with a message naming it, because that platform refuses a key below `vanillabp` which nothing
reads. The case to watch on either platform is a workflow module whose section is incomplete: a module
which says something and leaves something out ends the boot with a message naming every gap of the
application, while a module which says nothing at all is read as a module which does not want to
report, and the application starts. One INFO line per such module names the key which would let it
report, and the cockpit server never hears of it.

### Code changes

The details-provider methods and `BusinessCockpitService` keep their API. One attribute is refused now: a
`@UserTaskDetailsProvider` which names a `version` ends the boot with a message naming the method. Version 1
documented that attribute and never read it, and the events the adapter reacts to do not say which version of
a process they came from, so nothing could decide between two methods anyway. Match by `id` or `taskDefinition`
instead.

### A report is sent after your commit

A report is an outbox entry now, written in the transaction which caused it and dispatched once that transaction
committed. Your details provider therefore runs at dispatch time rather than inside the engine's own work, and
an aggregate it changes is saved in that later transaction rather than in the one the task ran in. What you get
for it is a report which survives a cockpit server that is down, and a burst of changes to one task which
collapses into a single report carrying the current state.

### What differs per BPMS

On Camunda 8 the cockpit's own three task listeners of a user task are byte-identical to the version-1 ones,
but the start of a workflow is now reported from an execution listener on every start event instead of one at
the process, which is what lets it name the business case the workflow is about. The model your application
deploys after the upgrade therefore differs from the one the cluster holds, and the first deployment creates a
new process version. Workflows which are already running stay on the version they started on and keep reporting
their user tasks.

On Camunda 7 the engine has to write history, which version 1 never asked of it: a workflow's lifecycle is
read from the engine's history now rather than from the Camunda Spring Boot starter's eventing. Every level from
`activity` upwards carries what is read, Camunda's default `audit` among them, so an engine you never lowered
needs no change; one whose history is switched off ends the boot with a message.

The full list per BPMS, the settings which are gone included, is the *Migrating from version 1* page of the
[Camunda 7](https://github.com/vanillabp/businesscockpit-camunda7-adapter/wiki/Migrating-from-version-1) and the
[Camunda 8](https://github.com/vanillabp/businesscockpit-camunda8-adapter/wiki/Migrating-from-version-1) wiki.

## 7. Migrate in five steps

0. **Camunda 8 with user tasks: check the models first, and finish what is open.** A user task modelled the way
   VanillaBP did up to 1.6.3, with a `formKey` in its `zeebe:formDefinition`, is not served by version 2. A BPMN
   process one of your `@WorkflowService` classes claims and which carries such an element does not deploy at all,
   so your application will not start until you have changed the model, and a task open on such an element can no
   longer be completed once you have upgraded
   ([the step](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/UPGRADE.md#check-your-user-task-models-and-finish-what-is-open)).
1. **Lift the runtime**: Java 21, Spring Boot 4 (or Quarkus 3.37), and fix the Spring imports its modularization
   moved.
2. **Swap the dependencies**: adapter artifact renamed, and on Quarkus add both extensions. Then build: the compiler
   points at the three removed overloads and at `@BpmnProcess.primary`. Persistence needs nothing here: what version
   1 could do, JPA and MongoDB through Spring Data, version 2 does out of the box.
3. **Declare your workflow modules** with a `META-INF/workflow-module` descriptor each (same ids as before) and
   delete the `WorkflowModuleProperties` bean method where one declared the module, then
   **move the configuration**: `default-adapter` → `prioritized-adapters`, adapter settings into
   `vanillabp.adapters.<id>.*`, and delete what the conventions now derive. Start the application and follow the
   startup messages, which name every missing key.
4. **Delete your transaction annotations** on workflow services and check that nothing else wraps a `@WorkflowTask`
   method in a transaction of its own. Where a class is the workflow service AND your business service, the
   annotation stays or the class gets split.
5. **Verify against your BPMS**: start one workflow of every process, complete an asynchronous task, correlate a
   message. On a remote BPMS also look into the outbox store once (entries should reach DONE) and decide your
   `retention`.

Migrating between BPMS, not versions, is a different topic: [BPMS migration](BPMS-migration).
