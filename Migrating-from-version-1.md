This page is for teams that run a VanillaBP 1 application. It lists every change you have to make, with before and
after. It also lists the behaviors that differ even where your code does not change.

In short: your business code stays. Dependencies, configuration and a few behaviors change. If you only want the
to-do list, go to [Migrate in six steps](#7-migrate-in-six-steps). Keep the
[upgrade notes](#8-the-upgrade-notes-of-each-repository) of VanillaBP and of your adapter open next to it.

You would rather not make the changes yourself? Let your coding agent do them with the VanillaBP upgrade skill, see
[Let your coding agent do the upgrade](#let-your-coding-agent-do-the-upgrade).

1. [What stays as it is](#1-what-stays-as-it-is)<br>
   Everything you do not have to touch, above all your business code.
1. [Dependencies](#2-dependencies)<br>
   The runtime versions, the renamed artifacts, and why persistence needs no change.
1. [Configuration](#3-configuration)<br>
   `default-adapter` becomes an order, the module descriptor, the adapter sections, and every key one by one.
1. [Code changes](#4-code-changes)<br>
   The main class, the three removed overloads, `@BpmnProcess.primary()`, the annotation you remove from your
   workflow services, and the setup of a Camunda 8 test on Camunda Process Test.
1. [Behaviors that differ](#5-behaviors-that-differ)<br>
   What behaves differently even where your code stays the same, what ends the first start, and the one case in
   operation which version 1 did not explain.
1. [Business Cockpit](#6-business-cockpit)<br>
   The renamed adapter artifacts, the moved keys, and the workflow module which quietly stops reporting.
1. [Migrate in six steps](#7-migrate-in-six-steps)<br>
   The order in which to do all of the above.
1. [The upgrade notes of each repository](#8-the-upgrade-notes-of-each-repository)<br>
   One file per repository, with one heading for each item to tick off.

## Let your coding agent do the upgrade

You would rather not make the changes yourself? The skill `vanillabp-upgrade-v1-to-v2` teaches a coding agent
such as Claude Code, GitHub Copilot, Cursor or Codex everything on this page. Install it into your project and ask
the agent to upgrade the application.

```bash
gh skill install vanillabp/skills vanillabp-upgrade-v1-to-v2   # GitHub CLI 2.90 or later
npx skills add vanillabp/skills                                # or with the skills registry
```

Then, in your project, ask for example: "Upgrade this application from VanillaBP 1 to VanillaBP 2." The skill
loads by itself when a task matches it. Other ways to install it, and the folder each agent reads, are in the
README of [vanillabp/skills](https://github.com/vanillabp/skills#installing).

The agent first tells you the steps of the upgrade, then looks, and only then changes:

1. It surveys the project and shows you a list of what it found: the runtime, the adapter, the workflow modules,
   every `vanillabp.*` key, every use of the removed API, and the items of the
   [upgrade notes](#8-the-upgrade-notes-of-each-repository) which apply to your adapter. That list is the
   checklist for the rest of the upgrade.
1. It looks for tests which prove that your workflows still do their job: tests of the whole application, or
   integration tests which start a workflow through your API or your business services and check the result
   against a real BPMS. It runs them on version 1 first, so you know they are green before anything changes. If
   there are none, it asks whether it should write them. A start after the upgrade does not prove that the
   workflows still behave. Tests it writes drive the application from outside and name no VanillaBP class, so they
   stay the same through the whole upgrade. Unit tests which mock VanillaBP classes do not count, because the
   upgrade rewrites them anyway.
1. It goes through the steps of [Migrate in six steps](#7-migrate-in-six-steps): runtime, dependencies, module
   descriptor and configuration, code. After each step it runs the same tests and tells you the result. Where a
   step alone does not give a runnable application yet, it compiles and measures again after the next step. A red
   test stops the upgrade until it is clear whether VanillaBP is the cause.
1. It asks you where the answer is yours to give. Examples are the attributes your aggregates share with the BPMS
   and the tenants your workflows were started in. See [Behaviors that differ](#5-behaviors-that-differ).
1. At the end it runs the tests once more, starts one workflow of every process against your BPMS and goes through
   the list.

Review its changes like those of a colleague. This page stays the reference: where the skill and this page
disagree, this page is right. If your application reports to the [Business Cockpit](#6-business-cockpit), the skill
covers that part too.

## 1. What stays as it is

- **Your business code.** `@WorkflowService`, `@WorkflowTask`, `@TaskId`, `@TaskParam`, `@TaskEvent`, the
  multi-instance annotations and `ProcessService` keep their meaning. No method changed its signature, except for
  the three removed overloads ([below](#removed-processservice-overloads)).
- **Your workflow aggregates**, their persistence and their relation to the workflow: one aggregate per workflow
  instance, no process variables.
- **Your BPMN models**, per BPMS (business process management system). The wiring conventions are unchanged.
  Camunda 8 models even stay byte-identical. VanillaBP 2 injects the same `zeebe:taskListener`s and subscription
  correlation keys as version 1 did, so the upgrade deploys **no new process version**. An adapter may still add
  something of its own to a model, and the Business Cockpit does. See [below](#6-business-cockpit).
- **Your workflow modules** as a concept, their ids and their configuration files per module
  (`<workflow-module-id>.yaml`/`.properties`). What changes is how you DECLARE a module, see
  [the descriptor](#workflow-modules-are-declared-by-a-descriptor-file).

## 2. Dependencies

### Runtime

| | Version 1 | Version 2 |
|---|---|---|
| Java | 17 | **21** |
| Spring Boot | 3.x, and 4.1 or 4.2 with the last releases | **4.2** |
| Quarkus | not yet supported | **4.0**, or 3.40 with VanillaBP 2.0 |

VanillaBP 2 is built and tested against Spring Boot 4.2, so this upgrade ends on Spring Boot 4.2. VanillaBP 2 runs on Spring Boot 4.1 as well.

On Quarkus the version depends on the release of VanillaBP. From 2.1 on, VanillaBP needs Quarkus 4. VanillaBP 2.0 needs
Quarkus 3.40, and there is no later release for Quarkus 3. If you already run VanillaBP 2.0 on Quarkus 3, nothing in
the API or the keys of VanillaBP changes with Quarkus 4. The work comes from Quarkus itself, and `quarkus update` does
most of it. Read the WARN lines of the first start: an old `quarkus.*` key does not stop the start, it is only ignored.
For example, `quarkus.hibernate-orm.database.generation` is now `quarkus.hibernate-orm.schema-management.strategy`.

If your application is not on Spring Boot 4.2 yet, take that step first, while you are still on VanillaBP 1. These
are the last releases of version 1. They were built against Spring Boot 4.1:

| Artifact | Version |
|---|---|
| `io.vanillabp:spring-boot-support` | 1.4.0 |
| `org.camunda.community.vanillabp:camunda7-spring-boot-adapter` | 1.6.0 |
| `org.camunda.community.vanillabp:camunda8-spring-boot-adapter` | 1.10.1 |
| `io.vanillabp.businesscockpit:camunda7-spring-boot-adapter` or `camunda8-spring-boot-adapter` | 0.4.3 |

Upgrade Spring Boot and these artifacts together, get the application running again, and only then move to
VanillaBP 2. That way the changes of Spring Boot 4 and those of VanillaBP 2 do not land in the same commit.

On Spring Boot 4.2, `spring-boot-support` 1.4.0 and `camunda8-spring-boot-adapter` 1.10.1 start the same way as on
4.1. If one of your version-1 artifacts does not start on Spring Boot 4.2, take Spring Boot 4.1 for this first
step. Then move to Spring Boot 4.2 together with VanillaBP 2.

Spring Boot 4 split `spring-boot-autoconfigure` into modules, so some Spring imports in your own code move. One
example is `@EntityScan`, which moves from `org.springframework.boot.autoconfigure.domain` to
`org.springframework.boot.persistence.autoconfigure`. The test slices also need explicit dependencies now. This is
a change in Spring, not in VanillaBP. Follow Spring Boot's own migration guide for it.

### Artifacts

The adapter artifacts were renamed (`<bpms>-spring-boot-adapter` → `<bpms>-adapter-spring-boot`). The Camunda 7
and Camunda 8 adapters also changed their groupId, from `org.camunda.community.vanillabp` to `io.vanillabp`.
Every adapter now also has a Quarkus artifact:

```xml
<!-- before (Spring Boot, Camunda 7) -->
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda7-spring-boot-adapter</artifactId>
  <version>1.x.x</version>
</dependency>

<!-- after -->
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>camunda7-adapter-spring-boot</artifactId>
  <version>2.0.0</version>
</dependency>
```

| BPMS | Spring Boot | Quarkus |
|---|---|---|
| Camunda 7 | `io.vanillabp:camunda7-adapter-spring-boot` | `io.vanillabp:camunda7-adapter-quarkus` |
| Camunda 8 | `io.vanillabp:camunda8-adapter-spring-boot` | `io.vanillabp:camunda8-adapter-quarkus` |

The Camunda 8 adapter is published once per Camunda 8 minor version. So its version ends with the line of your
cluster, for example `2.0.0-8.9`. Add that suffix to the version in your POM
([the step](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#the-artifact-version-names-the-camunda-8-minor)).

On **Spring Boot** the adapter brings in the platform integration as a transitive dependency, so one dependency is
enough. On **Quarkus** both VanillaBP and the adapter are Quarkus extensions, so you add both as dependencies (see
[Quarkus integration](Quarkus-integration)). Import the BOM of your platform first and then `io.vanillabp:vanillabp-bom`,
as [Taking versions](Platform-integrations#taking-versions-the-platform-bom-first) shows.

Some application modules must not depend on a specific BPMS. They use the support modules
`io.vanillabp:vanillabp-spring-boot-support` / `io.vanillabp:vanillabp-quarkus-support`. These carry the VanillaBP
APIs such a module needs to compile, and no API of any BPMS. They also bring along the
[integration SPI](Integration-SPI) (`io.vanillabp:vanillabp-integration-spi`) as a transitive dependency. SPI means
service provider interface. Here it is the set of interfaces your application may implement where VanillaBP needs
something only your application knows. Aggregate persistence is the main case.

A support module or an adapter brings `io.vanillabp:spi-for-java` along. So a module which depends on one of them
drops an explicit `spi-for-java` dependency, which version 1 projects often carry. Declare only what a module uses
directly, and check with `mvn dependency:tree` that no VanillaBP dependency also arrives through another one.

### Persistence needs no dependency change

Version 1 stored workflow aggregates through Spring Data, JPA or MongoDB, and a repository for the aggregate had to
exist. Version 2 does both out of the box, so nothing changes here. On Quarkus the built-in support covers more than
before. VanillaBP itself persists an aggregate which is managed by a Panache repository, written as a Panache active
record (JPA or MongoDB), or managed by a Spring Data repository.

Your own persistence is new in version 2. Its SPI, `io.vanillabp.integration.spi.AggregatePersistenceAware`, did
not exist in version 1, so there is nothing to migrate. It only matters once you want custom persistence.

## 3. Configuration

### `default-adapter` becomes `prioritized-adapters`

Version 1 named *the* adapter of a module. Version 2 names an ORDER of adapters, because several BPMS may serve one
application. This is what makes [BPMS migration](BPMS-migration) a matter of configuration. The key exists at the
same three levels as before:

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

The **first** entry starts new workflows. The others are asked about workflows started earlier. The most specific
value that is not empty wins as a whole. A workflow's list replaces the module's list, it does not merge with it. No
other setting works this way, so read again any list you wrote in version 1. The general rule is on
[the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at).

### Workflow modules are declared by a descriptor file

Version 1 had three ways to name a workflow module: `spring.application.name` (for applications with a single
module), the name of the module's configuration file, or a static bean method. That method declared the id together
with the module's properties class.

```java
// version 1
@Bean
public static WorkflowModuleProperties ModuleProperties() {

    return new WorkflowModuleProperties(
            LoanApprovalProperties.class,
            LoanApprovalProperties.WORKFLOW_MODULE_ID);

}
```

Version 2 wants the id written explicitly, in one place. Then a module travels with its own artifact, and both
platforms find it the same way. Add a text file **`META-INF/workflow-module`** whose content is the module id.

```
src/main/resources/META-INF/workflow-module      # content: loan-approval
```

Write one file per workflow module. In a multi-module project it goes into the artifact which implements that use
case. The details per platform are on [Spring Boot](Workflow-modules-in-Spring-Boot) and
[Quarkus](Workflow-modules-in-Quarkus). An application without any descriptor is treated as one single *global*
module. So the file is what makes a use case a module of its own.

Then delete the bean method. `WorkflowModuleProperties` no longer exists, so a project which keeps the method does
not compile. The properties class it named stays as it is, because the binding of a module's own configuration has
not changed.

Keep the ids you had. They name BPMS tenants and resource directories. If you change one, the running workflows of
that module are no longer connected to their configuration.

### A workflow module's own files are still defaults

This is unchanged from version 1. A file named after the workflow module (`loan-approval.yaml`,
`loan-approval-prod.properties`) holds defaults, and everything the application configures wins over it. Version 1
did this with a `PropertySourcesPlaceholderConfigurer`, which looked in the environment first. Version 2 puts the
module's property sources below everything else, and Quarkus does the same with ordinals. Both platforms now behave
the same way ([the order](Workflow-modules#configuration)).

What version 2 did add: these values are real configuration properties now. Version 1 kept them out of the
environment. `${...}` and `@Value` could see them, but `Environment#getProperty` and `@ConfigurationProperties`
could not. Now they can, so you can bind a workflow module to a `@ConfigurationProperties` class of its own.

### Adapter settings move to `vanillabp.adapters.<adapter-id>.*`

In version 1 an adapter's settings lived per workflow module
(`vanillabp.workflow-modules.<workflow-module-id>.adapters.<bpms>.*`). Its *connection* was configured by the BPMS' own Spring
integration: `camunda.bpm.*` for Camunda 7, and the Camunda Spring SDK's `camunda.client.*`/`zeebe.client.*` for
Camunda 8. In version 2 an **adapter id names one BPMS instance**. Everything that instance needs lives in its own
section. VanillaBP owns that section, and no BPMS-specific Spring configuration is involved:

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

An id which is **not** an adapter type needs `vanillabp.adapters.<adapter-id>.type`. This is how you tell two instances of
the same BPMS apart:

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

The exact keys belong to each adapter. See the adapter wikis:
[Camunda 7](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration),
[Camunda 8](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration).

### Key by key

| Version 1 | Version 2 | Note |
|---|---|---|
| `vanillabp.default-adapter` | `vanillabp.prioritized-adapters` | a list now, at all three levels |
| `vanillabp.workflow-modules.<workflow-module-id>.default-adapter` | `vanillabp.workflow-modules.<workflow-module-id>.prioritized-adapters` | |
| `…workflows.<bpmn-process-id>.default-adapter` | `…workflows.<bpmn-process-id>.prioritized-adapters` | |
| `vanillabp.workflow-modules.<workflow-module-id>.adapters.<adapter-id>.resources-location` | unchanged, but **optional** | derived as `classpath*:<workflow-module-id>/processes/<adapter-id>` (see [Workflow modules](Workflow-modules#where-vanillabp-looks-for-bpmn-files)) |
| `camunda.bpm.*` (Camunda 7 engine) | `vanillabp.adapters.<adapter-id>.*` | the adapter runs the plain engine itself, so the Camunda Spring Boot starter is gone. The keys are `database-schema-update`, `history-time-to-live`, `data-source-name` and `table-prefix`. The last one needs [a schema you create yourself](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#one-datasource-two-engines), because Camunda does not create tables with a prefix |
| `camunda.client.*` / `zeebe.client.*` (Camunda 8) | `vanillabp.adapters.<adapter-id>.*` | `mode`, `rest-address`, `grpc-address`, `prefer-rest-over-grpc`, `tenant-id`, `cluster-id`, `region`, `client-id`, `client-secret` |
| `…adapters.camunda8.task-timeout` | `job-timeout` | you can set it per adapter, workflow module, workflow and task |
| `…adapters.camunda7.use-bpmn-async-definitions` | — | you cannot configure this any more. The adapter decides about `asyncBefore`/`asyncAfter` on every element when it parses the model, with nearly the boundaries of version 1. A flag of your model does not count where the adapter wants none, and the log names it ([where a transaction begins and ends](https://github.com/vanillabp/camunda7-adapter/wiki/Home#where-a-transaction-begins-and-ends)). Version 2.0 did this for tasks only, so go to 2.1 or later |
| `…adapters.<bpms>.tenant-id` | `vanillabp.adapters.<adapter-id>.tenant-id` | the tenant now belongs to the BPMS INSTANCE, not to the workflow module. The key only NAMES the tenant. Without it the workflow module id is used, exactly as in version 1 |
| `…adapters.<bpms>.use-tenants: false` | `vanillabp.adapters.<adapter-id>.name-clash-avoidance: none` | one concept replaces it, see below |
| `…adapters.camunda8.task-id-as-hex-string` | — | **not a property to move, but data to migrate.** The ids your application stored while this was on have to be converted. The adapter tells you where it finds one ([the step](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#a-task-id-is-decimal-and-version-1s-hexadecimal-ids-are-data-to-migrate), [why](https://github.com/vanillabp/camunda8-adapter/blob/main/DECISIONS.md#12-a-task-id-is-decimal-and-version-1s-hexadecimal-ids-are-a-data-migration)) |
| `vanillabp.allow-connectors` | `vanillabp.adapters.<adapter-id>.allow-connectors` | the key moved under the ADAPTER. Connectors are a Camunda 8 concept, and no other BPMS has anything to do with the marker in the model. The three levels are the ones you had: adapter, workflow module and workflow. The default is still `false`. What changed: a more specific level may now switch it OFF as well as on. Version 1's booleans could only switch it on. A user task built from an element template now stays wired, so it needs a `@WorkflowTask` method. Version 1 skipped it. And every boot of a workflow module which allows connectors writes a warning. The warning names the elements the module handed over and what they cost, and no key turns it off ([Camunda 8 configuration](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#the-bpmn-model-for-camunda-8)) |
| `…adapters.camunda8.retry-backoff` | `vanillabp.adapters.<adapter-id>.retry-backoff` | the same as before: the backoff of a failed job, which you can set per workflow module, workflow and task. One difference, see [Behaviors that differ](#5-behaviors-that-differ): it has a default now. The adapter reads the `retryBackoff` task header of your model as before ([Camunda 8 configuration](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#a-backoff-the-model-brings)) |
| `vanillabp.resilience.*` | removed | nothing ever read it. Retry settings come back per adapter together with their first user, which is the row above |

### Keeping workflow modules apart: choose a mode

Version 1 kept a workflow module apart with a BPMS tenant, and you could switch that off per module
(`use-tenants`). Version 2 makes it one explicit setting with three values:

```yaml
vanillabp:
  adapters:
    camunda7:
      name-clash-avoidance: by-adapter   # tenant per workflow module (version 1's behavior)
      # name-clash-avoidance: use-prefix # no tenant, VanillaBP prefixes the identifiers
      # name-clash-avoidance: none       # nothing is scoped (the old 'use-tenants: false')
```

If you configure nothing, `by-adapter` applies. This is version 1's behavior on both Camunda adapters. So an
application upgraded from version 1 keeps its tenants without any configuration.

**Your adapter id, and why it is worth a thought now.** Version 1 had one adapter, and its id was its type. Version
2 keeps that: a section named `camunda7` or `camunda8` needs no `type`. Keep it while you run only one BPMS. Once a
second one joins, both need names of their own. That may be another cluster, another cluster version, or SaaS next
to on-premises. And you cannot rename the old one to a clearer name later. VanillaBP stores the adapter id to know
what belongs to which BPMS. So a rename creates a new adapter, next to workflows which nothing serves any more. What
that costs in detail, and how to change a BPMS instead, is on
[naming adapter ids, and never renaming them](BPMS-migration#naming-adapter-ids-and-never-renaming-them). If you
choose `none` instead, the adapter logs a WARN per workflow module which names the alternatives.
`accept-unscoped-identifiers: true` records that you made this decision.

Two settings which used to fit together now contradict each other, and the boot tells you. A `tenant-id` fails the
boot if no level uses `by-adapter`, because the deployment would ignore the configured name. Where `by-adapter`
does apply, Camunda 8 also asks the cluster before it deploys whether it can use the tenant at all.

Read [how name clashes are avoided](Workflow-modules#how-name-clashes-are-avoided) before you switch to
`use-prefix`. It changes the identifiers the BPMS sees, so it is a
[migration](BPMS-migration#leaving-tenants-behind), not a property change. Two notes for upgraders:

- **Camunda 7 users:** nothing to do. Version 1 deployed every workflow module into a tenant named after the
  module, and `by-adapter` is the default. So the identifiers the engine answers to stay the same, and the
  workflows you started in version 1 are found through their tenants. If you ran with `use-tenants: false`, set
  `none`. If you forget, the deployment still succeeds. So the adapter counts the workflows your configuration will
  not reach, and says so at every start.
- **Camunda 8 users:** nothing to do either, as long as your cluster has multi-tenancy enabled and knows the
  tenants. In version 1 `use-tenants` was on, and the tenant defaulted to the workflow module id. This is exactly
  what `by-adapter` deploys. Two cases need one line. A cluster WITHOUT multi-tenancy rejects a tenant id. And an
  application which ran with `use-tenants: false` keeps that scoping with
  `vanillabp.adapters.<adapter-id>.name-clash-avoidance: none`. Where the cluster refuses, the startup message names both
  ways out.

### What you may now delete

An application with **one adapter dependency and one workflow module needs no `vanillabp.*` property at all**. The
classpath is the configuration. The adapter section, the module section and `resources-location` are all derived.
Only what the BPMS itself needs remains, for example a cluster address. Everything you configured explicitly keeps
working.

**Two Camunda 8 tables, if you come from 1.6.3 or earlier.** After the upgrade nothing reads `CAMUNDA8_DEPLOYMENTS`
and `CAMUNDA8_RESOURCES`. They are the one thing worth dropping by hand
([the step](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#two-tables-of-version-1-can-be-dropped-by-hand)).

### A new section for remote BPMS: the outbox

An adapter whose BPMS is remote cannot take part in your local transaction. So it starts workflows in two phases,
through a transaction outbox. The outbox is a table of calls which VanillaBP writes in your transaction and carries
out after the commit. Coming from version 1, this concerns the Camunda 8 adapter. The outbox works out of the box,
and you can tune it with `vanillabp.outbox.*`. Read [what it guarantees](Spring-Boot-integration#what-the-outbox-guarantees)
before you go to production. Watching for blocked entries is a job for operations.

Four tables come with it, in the database where your workflow aggregates live:

- the outbox store,
- the payloads of the calls which carry one,
- the log of processed task deliveries, which keeps a redelivered task from running your handler twice,
- the claim which says which node removes the old rows tonight.

VanillaBP creates all four at startup. So an application which lets it do that has nothing to prepare. Some
applications have a schema which is reviewed and applied by their deployment pipeline. They set
`vanillabp.outbox.create-schema: false`, one switch for all four tables, and apply the statements themselves. The
statements ship as the artifact `io.vanillabp:vanillabp-schema`. It holds a Liquibase changelog and generated Flyway
scripts per database, and it pulls in no runtime. With the switch off, VanillaBP checks at startup that the tables
exist. If one is missing, it ends the boot and names that table, instead of failing at the first workflow start.
The details per platform are on [Spring Boot](Spring-Boot-integration#creating-the-tables-with-liquibase-or-flyway)
and [Quarkus](Quarkus-integration#creating-the-tables-with-liquibase-or-flyway).

If you forget the outbox, you do not find out in production. Say the first adapter in the priority list needs a
two-phase commit, and VanillaBP finds no outbox store. Then the application does not boot, and the message names
what to add. At the same moment VanillaBP checks the transaction the outbox entry would be written in. Camunda 7 is
included, which is new. The outbox itself is new as well, because version 1 had none. On Camunda 8 a listener
completed the job after your transaction had committed, so nothing about that call was written down. Version 1 left
no table of two-phase calls behind, so there is nothing to drain or carry over.

## 4. Code changes

### `ModuleAndWorkerAwareSpringApplication` is gone

Version 1 started an application with `ModuleAndWorkerAwareSpringApplication` from
`io.vanillabp:spring-boot-support`. Version 2 has no such class. Start with Spring Boot's own `SpringApplication`:

```java
// before
new ModuleAndWorkerAwareSpringApplication(MyApplication.class).run(args);

// after
SpringApplication.run(MyApplication.class, args);
```

The class did four things on top of `SpringApplication`. Each of them is now plain Spring Boot configuration:

- **The worker id.** It read `WORKER_ID` from the environment or the system properties `WORKER_ID` and `workerId`,
  fell back to `local` under the profile `local`, and put the value into the property `workerId`. Nothing in
  VanillaBP 2 reads that property. The Camunda 8 adapter 2.0 names each job worker
  `vanillabp-<adapter-id>-<job type>`. If your own code reads `workerId`, write `workerId: ${WORKER_ID}` into
  `application.yaml` and `workerId: local` into `application-local.yaml`. The Business Cockpit server is an
  application of its own and still reads `workerId` for its Kafka consumers.
- **The profile `local`.** Without any active profile it activated `local`. Write
  `spring.profiles.default: local` instead. It applies only while no profile is active.
- **The simulation profiles.** In the same case it activated a profile for each file `config/*simulation*.yaml`.
  The profile was the part of the file name after the workflow module id, so `loan-approval-simulation.yaml`
  activated `simulation`. Version 2 still reads such a file once its profile is active. So write
  `spring.profiles.default: local, simulation`.
- **The parent profiles.** A profile `x-y-z` also activated `x-y` and `x`, in front of it, so the values of
  `x-y-z` won. Name the parents yourself in that order: `SPRING_PROFILES_ACTIVE=x,x-y,x-y-z`. A profile group
  `spring.profiles.group.x-y-z: x-y, x` activates them too, but it puts them after `x-y-z`. Then their values
  win over the values of `x-y-z`.

### Removed `ProcessService` overloads

The overloads which take a message **object** are gone. They used the simple name of the object's class as the
message name. Message content never travels to the BPMS. So an object which only carries a name did not deserve an
API of its own:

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

Put the message's data into the aggregate before you correlate. As before, the aggregate is the single source of
truth.

### `@BpmnProcess.primary()` is gone

The place where a process is declared tells whether it is the primary one. `bpmnProcess` is primary,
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

Note that `secondaryBpmnProcesses` is **honored now**. The platform integration of version 1 ignored it. Every
declared BPMN process is wired for task processing. Secondary entries must name an explicit `bpmnProcessId`.

Some version 1 applications spread the processes of one workflow aggregate over several classes, each with its own
`bpmnProcess`. These have to bring them together. One class declares the process which `startWorkflow` starts. The
others go into its `secondaryBpmnProcesses`. Handlers may still live in separate classes, as long as each of them
declares that same `bpmnProcess`. Version 2 reports the problem while starting (Quarkus: while building). It does
not pick one of the processes by the order in which the classes were found.

A BPMN process also belongs to exactly one workflow aggregate. Two classes of different aggregates may have named the
same `bpmnProcess`. Version 1 logged a warning in that case and kept the class it found first. Version 2 stops the
start (Quarkus: the build). It does the same if one of the classes lists the process in `secondaryBpmnProcesses`.
The message names both classes and both aggregates. Then decide what the process is. If it is a workflow of its own,
only classes of its aggregate declare it. A call activity may still call it. In that case the mappings of the call
activity in your BPMS set up the data the called workflow gets. Still, two workflows are usually better started and
synchronised by messages. If the process is a step of another workflow, only the class of that workflow lists it in
`secondaryBpmnProcesses`. See
[Workflow tasks](Workflow-tasks#a-process-belongs-to-one-workflow-aggregate).

### Remove `@Transactional` from workflow services

Version 1 asked you to put `@Transactional(noRollbackFor = TaskException.class)` on workflow services. VanillaBP 2
manages the transaction around a `@WorkflowTask` method itself: it loads the aggregate, calls the method and saves
the aggregate. This **includes** the old contract. A `TaskException` commits the changes to the aggregate and
completes the task with a BPMN error.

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

A transaction boundary of your own around a handler may change when a rollback happens. That is why it has to go.
Code which CALLS `ProcessService` still needs a transaction. `startWorkflow`, `completeTask`, `cancelTask`,
`completeUserTask`, `cancelUserTask` and `correlateMessage` need an active one. The read-only viewer methods do
not.

**Keeping the version 1 annotation is valid too.** The startup check accepts a rollback rule which excludes
`TaskException`. So the version 1 line `@Transactional(noRollbackFor = TaskException.class)` boots and behaves as
before. The boot fails for an annotation which joins VanillaBP's transaction WITHOUT such a rule. With such an
annotation, a `TaskException` would throw away the aggregate changes instead of committing them. The check also
reports an annotation inherited from a superclass or an interface, and one hidden inside a custom annotation of
yours. If the annotation sits on a bean the handler CALLS, no startup check can see it. Then the task fails at
runtime, with a message which names the workflow, the task and the same two fixes. See
[Workflow tasks](Workflow-tasks#your-own-transaction-annotation-breaks-this-contract).

**First check whether the class is also your business service.** Small applications often keep everything in one
class. The `@WorkflowTask` methods sit next to the business methods your API calls. If you delete the annotation
there, the business methods lose their transaction too, and they still need one. VanillaBP wraps only
`@WorkflowTask` methods, and every call into `ProcessService` needs an active transaction. So a `startWorkflow`
from an endpoint fails once the annotation is gone. Nothing reports this. The application starts, the workflows
the BPMS drives keep working, and only the paths which start in your API break. You have two options. Split the
class, and move the `@WorkflowTask` methods into a class of their own, as the
[blueprints](https://github.com/vanillabp-blueprints) do. Or keep
`@Transactional(noRollbackFor = TaskException.class)` on the combined class, which the startup check accepts.
The one wrong option is to delete the annotation and leave the class combined.

A `javax.transaction.Transactional` carried over from Spring Boot 2 is honored by neither Spring Framework 7 nor
Quarkus. It does not break the contract. It simply does nothing. VanillaBP warns about it at startup, so you do
not rely on a transaction boundary which does not exist.

### Hand-written `ProcessService` implementations

`ProcessService` got new methods, and they are `default` methods so this does not break again. A VanillaBP adapter
implements `getProcessDefinitions`, `getBpmnXml`, `getWorkflowHistory` and `startWorkflowByMessage(A, String)`. So
test doubles keep compiling, and only `getWorkflowModuleId()` stays abstract.

Custom aggregate persistence is not part of the upgrade, because version 1 had no SPI for it
([above](#persistence-needs-no-dependency-change)). If you write an `AggregatePersistenceAware` now, note these
points. All its methods are `default` methods with guiding messages. `loadById(Object)` is the one to implement,
because VanillaBP loads aggregates itself (for task processing and aggregate sync). Some IDs do not convert from
and to `String` without loss. For such an ID, either name its type in `getAggregateIdType()`, or return `null`
there to own the serialized form. Remote BPMS also need `getAggregateIdName()`. Your own implementation always wins
over the built-in one.

### Tests on Camunda Process Test

On Camunda 8, a test on Camunda Process Test needs a new setup. Its test methods can stay.
`@CamundaSpringProcessTest` loads the application context first and starts its cluster after that. It gives the
cluster's address to Camunda's own Spring client only. The adapter builds its client while the context starts,
from `vanillabp.adapters.<adapter-id>.*`, so it never learns that address. It tries its default address and fails
the test when `startup-wait` runs out, ten minutes by default. Start the cluster yourself before the context, for
example with Testcontainers and the `camunda/camunda` image of your line, and hand its addresses to
`vanillabp.adapters.<adapter-id>.rest-address` and `grpc-address` in a `@DynamicPropertySource` method. The
integration tests of the Camunda 8 adapter work this way. If your test methods use `CamundaAssert`, keep
Camunda Process Test in its remote runtime mode on the same container. It deletes all data after each test
method, the deployment of your workflow module too, so set `camunda.process-test.data-deletion-mode: none` on
8.10, or give each test method a fresh context on 8.8 and 8.9. Tried with Spring Boot 4.1 against 8.8, 8.9 and
8.10, following Camunda's testing guide for
[8.8](https://docs.camunda.io/docs/8.8/apis-tools/testing/getting-started/),
[8.9](https://docs.camunda.io/docs/8.9/apis-tools/testing/getting-started/) and
[8.10](https://docs.camunda.io/docs/apis-tools/testing/getting-started/). The
[upgrade skill](https://github.com/vanillabp/skills/blob/main/skills/vanillabp-upgrade-v1-to-v2/references/tests.md)
has the code. A test on `@ZeebeSpringTest` moves to Camunda Process Test first, because Camunda removed it in
8.10 ([Camunda's migration guide](https://docs.camunda.io/docs/apis-tools/migration-manuals/migrate-to-camunda-process-test/)).
On Camunda 7 the test setup stays, apart from `camunda.bpm.*` keys in test resources, which end the start.

## 5. Behaviors that differ

Nothing to change in your code, but worth knowing before you go live.

- **A workflow whose aggregate shares everything does not start.** Of the items in this list, this is the one which
  stops your first boot. The [next section](#what-ends-the-first-start) lists the other checks which do. Version 1 had no sync model, and the embedded Camunda 7 engine read the aggregate live. So an
  application which never annotated anything now hands every attribute to the BPMS. You have two options. Say
  what the models need, with `@NoSyncWithBPMS` on the class and `@SyncWithBPMS` on the attributes an expression
  reads. Or allow it per workflow with
  `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.allow-full-sync-with-bpms: true`. This permission is
  not inherited, so you write it at every workflow it applies to
  (see [Workflow aggregates](Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)).
- **A task somebody else serves can say so.** Version 1 ended the start for every task without a `@WorkflowTask`
  method, user tasks included. Version 2 does the same. What is new is a way out for a task you leave to a task
  list or to another worker on purpose:
  `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.tasks.<element-id-or-task-definition>.implemented-externally: true`.
  This key is the one place where a task may also be named by its element id. Every other key below `tasks` takes
  the task definition (see [Workflow tasks](Workflow-tasks#a-task-something-else-serves)).
- **A process somebody else serves can say so.** Version 1 ended the start for every BPMN process which no
  `@WorkflowService` declared, even for a process which only sits in your file. Version 2 does the same. What is
  new is the way out: `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.implemented-externally: true`. Such
  a process is deployed with its file, and VanillaBP leaves it alone
  (see [Workflow tasks](Workflow-tasks#a-process-somebody-else-serves)).
- **An application can learn that a workflow ended.** Version 1 offered nothing for this, so applications
  modelled a service task in front of every end event. `@WorkflowEnded` replaces that
  (see [Starting workflows](Starting-workflows#when-a-workflow-ends)). The old service task keeps working. So this
  is something to simplify when you have time, not a migration step. **On Camunda 8, wait until the workflows you
  upgraded have ended** before you delete the old service task. A workflow started under version 1 never triggers
  the new notification ([the step](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#workflows-you-brought-with-you-end-in-silence-so-keep-the-old-service-task-for-now)).
  Camunda 7 needs no such wait.
- **BPMN signals can be sent.** Version 1 had no API for this, so you could use a signal event only between two
  elements of the same model. `ProcessService.sendSignal(name)` now broadcasts one
  (see [Message correlation](Message-correlation#signals-are-not-messages)). A signal is a broadcast, so it takes
  no workflow aggregate.
- **An application can tell the BPMS that the aggregate changed.** Version 1 pushed the aggregate only at its own
  sync points. So a conditional event had nothing to react to, and a gateway evaluated whatever the last completed
  task had written. `ProcessService.aggregateChanged(aggregate)` pushes on demand, and
  `aggregateChanged(aggregate, taskId)` pushes into the scope of one task instance
  (see [Workflow aggregates](Workflow-aggregates#telling-the-bpms-that-the-aggregate-changed)). On Camunda 7 this
  makes conditional events usable. On Camunda 8 it finds the workflow by searching the cluster. This is one of the
  reasons why that adapter needs a cluster it can search.
- **An aggregate in MongoDB which did not change is not written.** Version 1 wrote the aggregate after every
  `@WorkflowTask` method. On MongoDB that replaced the whole document, and with `@Version` the version went up each
  time. So the iterations of a parallel multi-instance failed on write conflicts, even when none of them changed
  anything. Version 2 writes only an aggregate which changed since it was loaded. A record which the aggregate only
  references may change without counting. With `@Version`, a handler which only reads no longer fails because
  somebody else changed the aggregate meanwhile, the same as on JPA
  (see [Workflow aggregates](Workflow-aggregates#what-looks-like-a-second-writer-and-is-not)). Check one thing
  before you go live: an aggregate which did not change fires no save event. A listener or callback which saves the
  documents behind `@DBRef` or `@DocumentReference` when the aggregate is saved (`onBeforeConvert`,
  `BeforeConvertCallback` and the like) no longer runs then, and a change made only to such a document is lost without
  a word. Save that document in your handler, through its own repository.
- **Workflows the BPMS starts on its own now get a workflow aggregate.** In version 1 you could not use a timer,
  signal or conditional start event. The workflow had no aggregate, so nothing could be routed to it. In
  VanillaBP 2 a `@WorkflowStartedByBpms` method of your workflow service builds the aggregate and gives the
  workflow its id (see [Starting workflows](Starting-workflows#a-workflow-nobody-started-through-vanillabp)).
  Nothing changes for the workflows you start yourself.
- **Remote BPMS start workflows in two phases.** `startWorkflow` no longer talks to the BPMS inside your
  transaction. An outbox entry is written in your transaction, and the instance is created after the commit. So a
  transaction which is rolled back can no longer leave a workflow behind. In exchange the start shows up in the
  BPMS a moment later, and it is **at-least-once**. A duplicate start is unlikely, because VanillaBP checks before
  it sends a call again. But it is not impossible. Camunda 7 now works this way as well. It delivers tasks inside
  the engine's transaction, but every operation which moves a workflow forward runs after your commit. So such an
  operation can be repeated when it loses a concurrency conflict. An application on Camunda 7 therefore needs a
  transaction outbox, which version 1 did not ask for.
- **On Camunda 8, a failed task is no longer tried three times.** Up to 1.7.0, VanillaBP 1 gave a failed job the
  three attempts Camunda gives it. From 1.7.1 on, and in version 2, a job runs again only where the model writes
  `retries` on its `zeebe:taskDefinition`. Without the attribute, the first exception of a handler raises an
  incident. If you come from 1.7.0 or older, add `retries` to every task which may safely run twice. Tasks which
  write the same aggregate at the same time need it, because one of them can fail on a version conflict
  ([Camunda 8 configuration](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#a-task-is-retried-only-where-the-model-asks-for-it)).
  On Camunda 7 nothing changes here. Its engine retries as before
  (see [Workflow tasks](Workflow-tasks#how-often-a-task-is-tried)).
- **A failed job waits ten seconds before the cluster hands it out again.** On Camunda 8, version 1 sent a
  backoff only where one was configured. So a handler which failed on something that needs a moment used up its
  three retries as fast as the cluster could deliver the job again. `vanillabp.adapters.<adapter-id>.retry-backoff` now
  defaults to `PT10S`. You can still set it per workflow module, workflow and task, and a value your application
  configured keeps its meaning. The second way version 1 offered still works too. A `retryBackoff` task header in
  the BPMN model, per element, is read as before. It no longer needs the `retries` attribute which version 1 also
  demanded. If a task is both configured AND modelled, the configured value of that one task wins, and one log
  line says so. Every level above the task loses to the model
  ([Camunda 8 configuration](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#a-backoff-the-model-brings)).
  The backoff matters only for a task whose model writes `retries`, see the item above.
- **A repeated delivery of a task no longer runs your handler again.** Remote BPMS deliver tasks at least once.
  Version 1 passed this straight through. So a redelivery called the `@WorkflowTask` method a second time, and
  every handler had to protect itself. VanillaBP 2 records what it processed and answers a repeated delivery from
  that record (see [Workflow tasks](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)). The
  guards in your handlers stay correct. They still cover what a record cannot: two deliveries running at the same
  time, and everything a handler does outside its transaction.
- **One error contract for `@WorkflowTask` methods** on all BPMS. A normal return completes the task. A
  `TaskException` becomes a BPMN error, and the aggregate changes are committed. Any other exception rolls the
  transaction back and leaves retrying to the BPMS. See [Workflow tasks](Workflow-tasks#how-often-a-task-is-tried).
- **Operations on existing workflows find their BPMS by asking.** `completeTask`, `cancelTask`, the user task
  operations and `correlateMessage` ask the prioritized adapters, and remember the answer. The task operations
  usually skip that question. When the task was delivered, VanillaBP wrote a record which names the BPMS that
  handed it out, see [The record also says which BPMS holds the task](Workflow-tasks#the-record-also-says-which-bpms-holds-the-task).
  A task or workflow which no BPMS knows raises a `TaskNotFoundException` / `WorkflowNotFoundException` with a
  guiding message. If it is already completed, the operation does nothing and logs a warning. While a BPMS cannot
  be reached, the operation fails. It does not fall back to another BPMS, because quietly using the wrong BPMS
  would be worse.
- **Configuration defects fail at startup, not at runtime.** The messages name the property keys to add. An
  application whose adapter section is missing still boots and tells you what to write. A section which really
  contradicts itself fails the boot.
- **The start names the expressions in your models.** Version 1 read none of them. Version 2 warns per BPMN
  process about an expression which walks a path (`${order.shipping.express}`) or calls something
  (`${count(order.items) > 3}`), because a rename in Java breaks it. An expression which only computes
  (`${not bigItem}`) gets a notice. An expression which names a single variable is not mentioned.
  [Workflow aggregates](Workflow-aggregates#decoupling-bpmn-from-the-data-model) has always recommended that kind.
  Nothing stops the start, and no model has to change. If a process is meant to stay as it is, write
  `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.accept-expressions-in-the-model: true`. The same key at
  the workflow module or at `vanillabp` covers everything below it
  (see [What the start says about your expressions](Workflow-aggregates#what-the-start-says-about-your-expressions)).
- **Process definition ids of the viewer API have a namespace**, `<adapter-id>#<native-id>`, and are
  opaque. Pass them back unchanged. Never parse them or build them yourself. See
  [Viewing workflows](Viewing-workflows).
- **`version` does what version 1 only documented.** The attribute exists on `@WorkflowTask` since version 1,
  and now also on `@WorkflowStartedByBpms` and `@WorkflowEnded`. Version 1 never evaluated it, so every method
  served every version. VanillaBP 2 matches it against the version of the deployed process definition which the
  BPMS reports. A boundary may also name a version tag of the model
  (see [Workflow tasks](Workflow-tasks#versions-of-a-process)). This has consequences for an application which
  already uses the attribute. Methods whose ranges were meant to be disjoint really are disjoint now. So a version
  which none of them serves fails the delivery, instead of running the first method. There is one exception, a
  task of the model the boot deploys. If none of its methods covers the version the BPMS gives that model, the
  boot ends (see [Workflow tasks](Workflow-tasks#the-version-your-start-deploys)). A BPMS which reports NO version
  reaches only methods without the attribute. So a task whose methods all name versions fails the delivery there.
  And two methods wired to one task with OVERLAPPING ranges fail the boot, where version 1 accepted them.
  Applications without the attribute see no change.
- **`@SyncWithBPMS`/`@NoSyncWithBPMS` are real now.** Version 1 documented them, but did not ship them. Without
  any annotation EVERY adapter shares everything, Camunda 7 included. Your models keep reading what they read in
  version 1, but now through process variables instead of a live read of the aggregate. As soon as you annotate
  one attribute, you are in charge. Read
  [Workflow aggregates](Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)
  before you annotate, because annotating a single attribute also decides what happens to all the others.
- **On Camunda 7 the live read of the aggregate is now a fallback, and it will be removed.** Version 1 answered
  every BPMN expression by reading the aggregate. Version 2 writes the shared values as process variables and lets
  the engine resolve them. Workflows which were already running when you upgraded have no such variables. So
  where the engine has none, the adapter still reads the aggregate, and logs once what it did. No version is named
  for the removal, so ask the VanillaBP team if you need a date. What you can watch is the adapter's own report.
  Once an hour it says how many workflows the fallback has served since the application started. That number
  falls by itself. A workflow stops needing the fallback as soon as it reaches the next point where the adapter
  writes the shared values. The sharing rules do not cover two cases at all, and both were legal in version 1: an
  attribute which can only be read as a FIELD, and an `isX()` method which returns something other than
  `boolean`. Give those a getter (`getX()`, or `isX()` returning boolean) and share it. While your application
  starts, the Camunda 7 adapter lists the expressions whose path stops before it reaches a value the engine holds.
  For each one it names the element, the segment where the path stops, and what this engine will do with the
  resulting null. That list is your migration backlog, but it is not complete. The check reads declared types. So
  it says nothing where a path runs through a `Map`, an interface or a collection without an element type. It
  also judges no method call. So it leaves out `${order.getTotal()}` and `${order.status.name()}`, although both
  stop working. Those two raise an incident which names the expression, so the engine tells you about them. The
  check exists for the silent cases. The main one is a conditional event. It answers a condition it cannot
  evaluate with false, and then waits forever.
- **On Camunda 8 your running workflows already have their variables, and two things can spoil that.** Version 1
  handed the whole workflow aggregate to every command it sent. So an instance started under version 1 has a
  process variable for everything its JSON serialization could read, including the ID attribute. That ID variable
  is what version 2 looks for when it probes the cluster. Two narrow cases break this, and both are in your code,
  not in your configuration. First, the aggregate's ID attribute may be renamed for JSON (`@JsonProperty` on the
  ID). Then version 1 wrote the variable under the JSON name, while version 2 looks for the name your persistence
  reports. Every probe for an instance from before the upgrade finds nothing. Second, version 1 serialized FIELDS,
  and version 2 does not. Such a variable keeps the last value version 1 wrote, forever, because version 2 only
  refreshes what it reads from a getter. The value is stale, not missing. So give such an attribute a getter and
  share it.
- **A message starts only the process of its own `ProcessService`.** Version 1 handed the message of
  `startWorkflowByMessage` to the BPMS, so every process with a start event for that name started. Version 2
  refuses a message which the model of the service's own process does not start. It throws an
  `IllegalArgumentException` which names the messages that do. If your code started another process this way,
  call the `ProcessService` of that process instead
  (see [Message correlation](Message-correlation#starting-a-workflow-by-message)). An adapter which cannot name the
  messages of its model is not checked, and the start says so.
- **Camunda 8 cannot cancel a user task managed by Camunda with a BPMN error** (`cancelUserTask`), and an error
  with guidance tells you so. Clusters up to 8.9 have no command for it. The listeners of 8.10 make it possible, but
  the adapter does not use them for this yet, on any release line. So you take such a task away in your model
  ([the step](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#cancelusertask-has-no-command-on-the-cluster-yet)).

### What ends the first start

Version 2 checks more at startup than version 1 did. Many of these checks end the start. The message names the
cause and the way out. This list names every such check which a version 1 application can run into. Each item is
also a heading in the [upgrade notes](#8-the-upgrade-notes-of-each-repository), and its link leads to the details.

On every BPMS:

- **A key below `vanillabp` which nothing reads.** Version 1 on Spring Boot ignored such a key. Now a typo, a key at
  the wrong level, or a key of version 1 such as `default-adapter` ends the start. The message names the key you
  most likely meant ([the step](https://github.com/vanillabp/adapter-platform-integration/blob/main/UPGRADE.md#what-the-startup-says-about-a-configuration)).
- **A shared value which is neither a `boolean` nor a text.** A decimal, a date or a number reaches the BPMS only
  if the workflow lists it in `declared-aggregate-values`. Write these entries before you upgrade
  ([Which types may travel](Workflow-aggregates#which-types-may-travel)).
- **A shared `java.util.Calendar`.** Share an `Instant` instead, or keep the attribute away from the BPMS with
  `@NoSyncWithBPMS` ([the step](https://github.com/vanillabp/adapter-platform-integration/blob/main/UPGRADE.md#a-javautilcalendar-is-refused-a-date-travels-as-an-instant)).
- **A workflow service which is not a bean.** VanillaBP looks for `@WorkflowService` among your beans now. It no
  longer scans the classpath. The annotation is also refused on an interface and inside an annotation of your own
  ([the step](https://github.com/vanillabp/adapter-platform-integration/blob/main/UPGRADE.md#a-workflow-service-is-found-because-it-is-a-bean)).

On Camunda 7 and on Camunda 8:

- **A standard loop in a model.** Neither engine runs one, so the activity ran only once in version 1 too. Now the
  deployment refuses the model. Draw the loop with a gateway, or use a multi-instance element
  ([Camunda 7](https://github.com/vanillabp/camunda7-adapter/wiki/Deviations#a-standard-loop-is-refused-while-deploying),
  [Camunda 8](https://github.com/vanillabp/camunda8-adapter/wiki/Deviations#a-standard-loop-is-refused-while-deploying)).
- **A listener which a `@WorkflowTask` method serves.** Version 1 served some listeners and did not document it.
  Version 2 serves them only with `allow-listeners: true`
  ([Camunda 7](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#listeners-somebody-modelled),
  [Camunda 8](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#a-listener-in-your-model-has-to-be-allowed-now)).
- **`@MultiInstanceElement` for an element which names no item.** Version 1 passed `null`. Name the item in the
  model, or drop the parameter
  ([Camunda 7](https://github.com/vanillabp/camunda7-adapter/blob/main/UPGRADE.md#a-handler-asking-for-an-item-the-model-hands-none-over-for-ends-the-boot),
  [Camunda 8](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#a-handler-asking-for-an-item-the-model-hands-none-over-for-ends-the-boot)).
- **One BPMN process id in two workflow modules which share a scope.** This happens when one `tenant-id` covers the
  whole adapter. On Camunda 8 it also happens when both modules use `name-clash-avoidance: none`. Give one of the
  modules a `tenant-id` of its own
  ([Camunda 7](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#two-workflow-modules-using-the-same-bpmn-process-id),
  [Camunda 8](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#two-workflow-modules-with-the-same-bpmn-process-id)).

On Camunda 7:

- **A key of Camunda's Spring Boot starter.** Every `camunda.bpm.*` key ends the start, and the message says what to
  write instead ([the keys](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#keys-of-camundas-spring-boot-starter-end-the-boot)). If you set
  `camunda.bpm.history-level`, write the same value at `vanillabp.adapters.<adapter-id>.history-level`. The engine
  refuses a level which does not match the one in its database
  ([history](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#how-much-history-the-engine-writes)).
- **The wakeup job executor of version 1.** `camunda.bpm.job-execution.wakeup` is one of those keys. The feature is
  now `vanillabp.adapters.<adapter-id>.sleep-until-something-is-due: true`. Without it the engine polls every 5 to
  60 seconds again. The key needs a database index, and it changes the order in which jobs are picked up
  ([Letting an idle engine go quiet](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#letting-an-idle-engine-go-quiet)).
- **`camunda.bpm.job-execution.deployment-aware`.** Remove it. The job executor is always deployment-aware now. A
  node no longer fetches the jobs of a deployment which none of your workflow modules made
  ([Which jobs a node fetches](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#which-jobs-a-node-fetches-also-during-a-rolling-update)).
- **Several datasources, and none chosen for the engine.** A bean `camundaBpmDataSource` is still the engine's
  datasource, as in version 1. Without it, name one with `vanillabp.adapters.<adapter-id>.data-source-name`
  ([Choosing the datasource](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#choosing-the-datasource),
  [the step](https://github.com/vanillabp/camunda7-adapter/blob/main/UPGRADE.md#a-camundabpmdatasource-works-as-before-and-a-camundabpm-key-ends-the-boot)).
- **A `ProcessEnginePlugin` bean which changes a setting the adapter sets**, such as the class loader or
  `jobExecutorDeploymentAware`. `allow-plugins-to-change-adapter-settings: true` lets it through
  ([plugins](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#a-plugin-may-not-change-what-the-adapter-sets)).
- **A health group which lists `processEngine` or `jobExecutor`.** These health contributors are gone, so Spring
  Boot refuses to start. Remove them from the group
  ([the step](https://github.com/vanillabp/camunda7-adapter/blob/main/UPGRADE.md#camundas-spring-boot-starter-no-longer-builds-the-engine)).
- **An *Expression* task whose method declares `@TaskId`.** The engine completes such a task at once, so it cannot
  stay open. Wire it by *Delegate expression*
  ([the step](https://github.com/vanillabp/camunda7-adapter/blob/main/UPGRADE.md#a-task-which-has-to-stay-open-but-is-wired-by-expression-ends-the-boot)).
- **A bean or a shared attribute named like a task definition.** In version 1 the bean got the expression, and
  your method never ran
  ([Camunda 7 deviations](https://github.com/vanillabp/camunda7-adapter/wiki/Deviations#a-task-definition-named-like-a-bean-or-a-shared-attribute-is-refused)).
- **An external task (`camunda:topic`).** The adapter does not serve it. If a worker of your own does, mark the task
  with `implemented-externally: true`
  ([Camunda 7 deviations](https://github.com/vanillabp/camunda7-adapter/wiki/Deviations#external-tasks-are-not-supported)).

On Camunda 8:

- **A user task with a `formKey`**, as VanillaBP modelled it up to 1.6.3. This is step 0 of
  [Migrate in six steps](#7-migrate-in-six-steps).
- **A cluster which cannot be searched.** The cluster needs secondary storage, and the adapter's credentials must
  be allowed to read. From 1.7.0 on, version 1 needed this too, but nobody wrote it down
  ([Camunda 8 deviations](https://github.com/vanillabp/camunda8-adapter/wiki/Deviations#the-cluster-has-to-be-one-the-adapter-can-search)).
- **An ad-hoc subprocess with a `zeebe:taskDefinition` of its own.** No `@WorkflowTask` method can serve it. Let
  the model name the activities in `activeElementsCollection` instead
  ([Camunda 8 deviations](https://github.com/vanillabp/camunda8-adapter/wiki/Deviations#the-job-worker-flavour-of-an-ad-hoc-subprocess-is-not-served)).
- **A job type written as an expression** (`=...`). A worker subscribes to a fixed name, so nobody would serve the
  element. Write a fixed name
  ([Camunda 8 deviations](https://github.com/vanillabp/camunda8-adapter/wiki/Deviations#a-job-type-written-as-an-expression-is-refused-where-you-claim-the-process)).
- **A form reference written as an expression.** The reference is the task definition of the user task. Write a
  fixed name, or model one user task per form
  ([Camunda 8 deviations](https://github.com/vanillabp/camunda8-adapter/wiki/Deviations#a-form-reference-written-as-an-expression-is-refused-where-you-claim-the-process)).

### A user task your cockpit showed as active while a check answered 404

This is about Camunda 8 only, and only if you have seen it. The Business Cockpit shows a user task as active, but a
check about that same task answers `404`. Under version 1 this had one of two causes. Version 2 has neither.

The first cause is the storage the question went to. Version 1 asked whether a user task still exists with a
`UserTaskGet`. That reads the cluster's searchable storage. An exporter writes that storage, and the exporter runs
behind the engine. Your application, and with it the cockpit's record, learns about a task earlier. It learns from
the `creating` task listener, a job which the engine hands out before the task even exists. So for a while the
cockpit has the task and the storage does not. We measured this on 2026-09-28 against `camunda/camunda:8.8.39`,
`camunda/camunda:8.9.21` and `camunda/camunda:8.10.0-rc1`, counting from the moment the listener job arrived. The
storage answered `404` for 1667 ms on 8.8, 649 ms on 8.9 and 219 ms on 8.10. Under load the gap is as long as your
exporter's backlog. Version 2 asks the engine instead, with an `UpdateUserTask` which changes nothing. In the same
runs it answered `204` after 12 ms, 21 ms and 13 ms, in the same order.

The second cause is the shape of the task, and there the `404` never goes away. A user task served by a job worker
has no user task record in the cluster at all. Version 1 modelled user tasks this way up to its release 1.6.3.
Such a task only has a job, and the id your application holds for it is that job's key. So every question asked as
if it were a user task misses. In the same runs `UserTaskGet`, the empty `UpdateUserTask` and the user task search
answered only "not found" for a full minute. At the same time the job command on the same key was accepted, and
the engine said it still holds the instance. Version 2 does not serve that shape, and names it while it deploys.
This is the first thing to do in [Migrate in six steps](#7-migrate-in-six-steps): change those models, and
finish what is open on them before you upgrade.

### What the upgrade costs under load

Your business code pays nothing here. The outbox does. Version 1 wrote no outbox entry and kept no record of task
deliveries. So everything below is work which version 2 does around code you do not touch. It is counted in rows,
transactions and threads. No milliseconds appear, because a time measured on one machine is read as a promise on
another.

A workflow start costs one outbox entry. It is written in your transaction, which still commits once. The call to
the BPMS then runs after that commit, in a transaction of its own and on a thread which is not yours. On Camunda 8
that second transaction is new. On Camunda 7 it is not. Version 1 wrote a job of its own engine inside your
transaction, and the job executor carried it out afterwards. So the count is the same. What changed is the table
the row goes into and the thread which picks it up.

On Camunda 7 an application pays when it answers a message, and also when it completes or cancels a task. Version
1 called the embedded engine while your transaction was open, so your commit covered that work. Version 2 writes
an entry for it, which is one row and one transaction more than before. On Camunda 8 those operations left the
committing thread under version 1. Now they are entries, like the start.

Every task delivery costs one record, written in the transaction of your handler. It costs no transaction of its
own. This record answers a repeated delivery, instead of running your `@WorkflowTask` method a second time.

Your own handler is not in those numbers, but it did move. Under version 1 it ran inside the engine's job
transaction on Camunda 7, and inside the transaction your `@Transactional` opened on Camunda 8. Now it runs inside
a transaction which VanillaBP opens around it. How long it holds that transaction is still up to you.

The threads are what you need to size. On Camunda 7, version 1 ran its engine calls on the engine's job executor.
Camunda's Spring Boot starter starts it with three threads and grows it to ten. On Camunda 8, version 1 used the
thread which committed, so it had as many threads as your requests. Version 2 dispatches on four threads
(`vanillabp.outbox.dispatch-threads`). The workflow aggregate decides which of them takes an entry. So the
operations of one workflow keep their order, while different workflows run at the same time. On Camunda 7 those
four threads are a second pool, not a replacement. The engine's job executor is still there and still delivers
your tasks. The dispatch threads carry the calls VanillaBP makes into the engine. Some applications raised
`camunda.bpm.job-execution.max-pool-size` because the job executor was their bottleneck. They now have two numbers
to raise. Both pools use connections of the database where your workflow aggregates live.
[What VanillaBP is sized for](What-VanillaBP-is-sized-for) has the rest of the picture.

## 6. Business Cockpit

An application which reported to the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit)
keeps its Java code. `@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, `@DetailsEvent`, the prefilled
details objects and `BusinessCockpitService` are unchanged. What changes is the dependency, where the keys live,
and the moment a report is sent.

### The artifacts

Version 1 shipped the cockpit's integration as adapters in the cockpit's own repository:
`io.vanillabp.businesscockpit:camunda7-spring-boot-adapter` and `camunda8-spring-boot-adapter`, on top of
`adapters-commons`. They ran on Spring Boot only, and only next to VanillaBP 1's `spring-boot-support`. Version 2
makes the cockpit an adapter of its own, which you add next to the adapter of your BPMS. The VanillaBP core has its
own word for such a thing, and the [glossary](Home#glossary) puts both side by side. There is one repository per
BPMS and one variant per platform. All of them use the group `io.vanillabp.businesscockpit`:

| BPMS | Spring Boot artifact | Quarkus extension | Documentation |
|---|---|---|---|
| Camunda 7 | `businesscockpit-camunda7-adapter-spring-boot` | `businesscockpit-camunda7-adapter-quarkus` | [Wiki](https://github.com/vanillabp/business-cockpit-camunda7-adapter/wiki) |
| Camunda 8 | `businesscockpit-camunda8-adapter-spring-boot` | `businesscockpit-camunda8-adapter-quarkus` | [Wiki](https://github.com/vanillabp/business-cockpit-camunda8-adapter/wiki) |
| Process-Engine-API | `businesscockpit-process-engine-api-adapter-spring-boot` | `businesscockpit-process-engine-api-adapter-quarkus` | [Wiki](https://github.com/vanillabp/business-cockpit-process-engine-api-adapter/wiki) |

The Camunda 8 artifact is released once per Camunda 8 minor version. So its version names the line it was built
against, for example `1.0.0-8.9`. The Process-Engine-API variant has no predecessor in version 1. Its wiki says what that
engine can tell the cockpit today, and what it cannot. On Quarkus the platform-neutral part is a Quarkus extension
of its own. You add it next to the BPMS extension, as the wikis show.

Import `io.vanillabp.businesscockpit:business-cockpit-bom` in `dependencyManagement`, on Spring Boot and on Quarkus,
after the BOM of your platform and after `io.vanillabp:vanillabp-bom` (see [Taking versions](Platform-integrations#taking-versions-the-platform-bom-first)).
It manages the versions of the cockpit's own artifacts, such as `business-cockpit-spring-boot-support` and
`business-cockpit-quarkus-support`, and imports `io.vanillabp:vanillabp-bom`. It imports no BOM of Spring Boot or
Quarkus, so your application keeps the framework versions it chooses itself. The cockpit adapters keep their own
version, because they are released in their own repositories.

### The configuration stays where it is

The Business Cockpit reads the same keys as in version 1, in the same places: `vanillabp.cockpit.*` for the whole
application, `vanillabp.workflow-modules.<workflow-module-id>.cockpit.*` for a workflow module, and
`vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.cockpit.*` with its `user-tasks.<task-definition>.cockpit.*` for the two
levels below. An application upgrades by changing a dependency. How the cockpit changed inside is nothing its
configuration needs to know about. The keys which are gone, and the reason for each, are on the *Configuration*
page of the wiki for your BPMS
([Camunda 7](https://github.com/vanillabp/business-cockpit-camunda7-adapter/wiki/Configuration),
[Camunda 8](https://github.com/vanillabp/business-cockpit-camunda8-adapter/wiki/Configuration),
[Process-Engine-API](https://github.com/vanillabp/business-cockpit-process-engine-api-adapter/wiki/Configuration)).

VanillaBP itself declares nothing below `vanillabp.cockpit`. The cockpit binds that part of the tree itself. A
BPMS adapter uses the same overlay for its own keys. So a key which belongs neither to VanillaBP nor to the cockpit
ends the start, instead of being ignored.

A key of version 1 which is gone ends the start too, and the message says what became of it. The cockpit's
[migration page](https://github.com/vanillabp/business-cockpit/wiki/Migrating-from-version-1#the-keys-which-are-gone)
lists them. Also watch for a workflow module whose section is incomplete. A module which sets some keys and leaves others out ends
the boot. The message names every gap in the application. A module which sets nothing at all is read as a module
which does not want to report, and the application starts. One INFO line per such module names the key which
would let it report. The cockpit server never hears about that module.

### Code changes

The details provider methods and `BusinessCockpitService` keep their API. One attribute takes effect now: the
`version` of `@UserTaskDetailsProvider`. Version 1 documented it and never read it, so a method which carried one
served every version of your model. Now it picks the method, and `@WorkflowDetailsProvider` has the same attribute.
A method which names no version keeps serving every version, so an application which never wrote the attribute
reports what it always reported. See the cockpit's
[migration page](https://github.com/vanillabp/business-cockpit/wiki/Migrating-from-version-1).

### A report is sent after your commit

A report is now an outbox entry. It is written in the transaction which caused it, and sent once that transaction
has committed. So your details provider runs at dispatch time, not inside the engine's own work. If it changes an
aggregate, the change is saved in that later transaction, not in the one the task ran in. In return, a report
survives a cockpit server which is down. And a burst of changes to one task collapses into a single report with the
current state.

### What differs per BPMS

On Camunda 8 the cockpit's own three task listeners of a user task are byte-identical to the version 1 ones. But
the start of a workflow is now reported from an execution listener on every start event, instead of one listener
on the process. This lets the report name the business case the workflow is about. So the model your application
deploys after the upgrade differs from the one the cluster holds, and the first deployment creates a new process
version. Workflows which are already running stay on the version they started on, and keep reporting their user
tasks.

On Camunda 7 the engine has to write history, which version 1 never asked of it. A workflow's lifecycle is now read
from the engine's history, not from the eventing of the Camunda Spring Boot starter. Every history level from
`activity` upwards has what is read, including Camunda's default `audit`. So an engine whose level you never
lowered needs no change. An engine whose history is switched off ends the boot with a message.

The full list per BPMS, including the settings which are gone, is on the *Migrating from version 1* page of the
[Camunda 7](https://github.com/vanillabp/business-cockpit-camunda7-adapter/wiki/Migrating-from-version-1) and the
[Camunda 8](https://github.com/vanillabp/business-cockpit-camunda8-adapter/wiki/Migrating-from-version-1) wiki.

## 7. Migrate in six steps

Keep the [upgrade notes](#8-the-upgrade-notes-of-each-repository) of VanillaBP and of your adapter open while you
work. Each heading in them is one item to tick off.

0. **Camunda 8 with user tasks: check the models first, and finish what is open.** Up to 1.6.3, VanillaBP
   modelled a user task with a `formKey` in its `zeebe:formDefinition`. Version 2 does not serve such a user task.
   A BPMN process which one of your `@WorkflowService` classes claims, and which has such an element, does not
   deploy at all. So your application will not start until you have changed the model. And a task open on such an
   element can no longer be completed once you have upgraded
   ([the step](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#check-your-user-task-models-and-finish-what-is-open)).
1. **Lift the runtime**: Java 21, Spring Boot 4.2 (or [Quarkus](#runtime)). If you are not on Spring Boot 4.2 yet, first
   move there on VanillaBP 1 with [the last releases of version 1](#runtime). Fix the Spring imports which moved
   when Spring Boot was split into modules.
2. **Swap the dependencies**: the adapter artifact was renamed, and on Quarkus you add both extensions. Then
   build. The compiler points at `ModuleAndWorkerAwareSpringApplication`, at the three removed overloads and at
   `@BpmnProcess.primary`. Persistence needs nothing here. What version 1 could do, JPA and MongoDB through Spring
   Data, version 2 does out of the box.
3. **Declare your workflow modules** with one `META-INF/workflow-module` descriptor each (same ids as before).
   Delete the `WorkflowModuleProperties` bean method where one declared the module. Then
   **move the configuration**: `default-adapter` → `prioritized-adapters`, adapter settings into
   `vanillabp.adapters.<adapter-id>.*`, and delete what the conventions now derive. Start the application and follow the
   startup messages. They name every missing key. [What ends the first start](#what-ends-the-first-start) lists
   the other checks.
4. **Delete your transaction annotations** on workflow services. Check that nothing else wraps a `@WorkflowTask`
   method in a transaction of its own. Where a class is the workflow service AND your business service, either the
   annotation stays or you split the class.
5. **Verify against your BPMS**: start one workflow of every process, complete an asynchronous task, and correlate
   a message. On a remote BPMS also look into the outbox store once (entries should reach DONE), and decide on
   your `retention`.

## 8. The upgrade notes of each repository

Each repository keeps a file `UPGRADE.md` with its steps from version 1 to 2.0. This page tells the whole story in
one place. The files are shorter and sorted by repository. The files of VanillaBP and of the Camunda adapters start
with a short version on one screen. Begin there. Below it, each heading is one item, so you can go through a file
and tick off what applies to you.

| Repository | What its notes cover |
|---|---|
| [adapter-platform-integration](https://github.com/vanillabp/adapter-platform-integration/blob/main/UPGRADE.md#short-version) | VanillaBP itself: runtime, dependencies, configuration, your code and the behavior on every BPMS. Read it in any case. |
| [spi-for-java](https://github.com/vanillabp/spi-for-java/blob/main/UPGRADE.md) | The API your code compiles against: the removed overloads, `@BpmnProcess.primary()` and the new `default` methods of `ProcessService`. |
| [camunda7-adapter](https://github.com/vanillabp/camunda7-adapter/blob/main/UPGRADE.md#short-version) | What Camunda 7 asks on top: the engine the adapter now builds itself, the keys of Camunda's starter, the job executor, and the models the deployment refuses. |
| [camunda8-adapter](https://github.com/vanillabp/camunda8-adapter/blob/main/UPGRADE.md#short-version) | What Camunda 8 asks on top: one artifact per cluster line, what the cluster must offer, the moved keys, and the models the deployment refuses. |
| [cibseven-adapter](https://github.com/vanillabp/cibseven-adapter/blob/main/UPGRADE.md) | Version 1 had no CIB seven adapter. The file sends you to the Camunda 7 notes and says what changed for the web applications. |
| [business-cockpit](https://github.com/vanillabp/business-cockpit/blob/main/UPGRADE.md) | If your application reports to a Business Cockpit, start with its [short version](https://github.com/vanillabp/business-cockpit/blob/main/UPGRADE.md#short-version), the full section is [Up to 1.0.0](https://github.com/vanillabp/business-cockpit/blob/main/UPGRADE.md#up-to-100). Some of its entries end the start of a reporting application, for example a key the adapter does not read. Skip the entries about the cockpit application itself. [Section 6](#6-business-cockpit) and the cockpit's [migration page](https://github.com/vanillabp/business-cockpit/wiki/Migrating-from-version-1) say more. |

Version 1 had no Operaton adapter either, and that adapter has no such file. Its README says how to
[move there from Camunda 7](https://github.com/vanillabp/operaton-adapter#migrating-from-camunda-7).

Moving between BPMS, not between versions, is a different topic: [BPMS migration](BPMS-migration).
