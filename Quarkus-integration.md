# Using VanillaBP in Quarkus Projects

This section explains the minimum you need to know to get VanillaBP running in a Quarkus project: structure and dependencies, no theory.

1. [Choose an appropriate project structure](#choose-an-appropriate-project-structure)<br>
   VanillaBP works for both monolithic applications and microservices. It scales from small, single-module projects to large, multi-module Maven or Gradle builds. The chosen setup determines which dependencies are required.
2. [Add the required dependencies to the correct Maven/Gradle modules](#add-the-required-dependencies-to-the-correct-mavengradle-modules)<br>
   VanillaBP provides a small set of dependencies, each with a clearly defined purpose. Add each of them where it belongs.
3. [Persisting workflow aggregates](#persisting-workflow-aggregates)<br>
   VanillaBP saves and loads your aggregate on your behalf. Panache (JPA and MongoDB, repository and active record) and Spring Data repositories are served out of the box; any other persistence is a bean of yours.
4. [Configure the transaction outbox](#configure-the-transaction-outbox)<br>
   Required only for adapters of remote BPMS: VanillaBP uses a transaction outbox to start workflows reliably. It works out of the box and can be tuned via `vanillabp.outbox.*` properties.
5. [Configure the adapters](#configure-the-adapters)<br>
   Each BPMS used gets a section below `vanillabp.adapters`. Optional settings cover the behavior on deployment failures and resilience against temporarily unavailable BPMS.

## Choose an appropriate project structure

VanillaBP supports business process applications built as a monolith or as microservices. Both approaches work for single-module setups as well as for large, multi-module Maven or Gradle projects.

If you use multiple modules, you typically separate *workflow modules* from the main Quarkus application. You find concrete examples on the [workflow modules](Workflow-modules-in-Quarkus#defining-a-workflow-module) page.

To increase decoupling, each workflow module can provide its own configuration files (YAML and/or `.properties`) named after the [workflow module ID](Workflow-modules#workflow-module-id). These files are automatically loaded and merged into the Quarkus configuration, with higher priority than `application.yaml` / `application.properties`. Profile-specific variants (e.g. `loan-approval-prod.yaml`) are supported as well. In multi-module projects, the configuration files can be placed in a subdirectory named after the workflow module ID (e.g. `loan-approval/loan-approval.yaml`), following the same convention used for all other workflow module resources.

The key principle: place everything a workflow module needs into its own configuration files. The `application.yaml` should only contain values that are truly cross-cutting — such as database settings, server configuration, or VanillaBP adapter definitions. Module-specific properties like endpoint URLs, timeouts, or feature flags belong in the module's own files. This way, the workflow module increasingly becomes a self-contained application within the application. See [Configuration](Workflow-modules-in-Quarkus#configuration) for details and precedence rules.

## Add the required dependencies to the correct Maven/Gradle modules

Depending on your project structure, you need to add the following dependencies.

1. `io.vanillabp:vanillabp-quarkus-integration`:<br>
   This is the core VanillaBP Quarkus extension. Add it to the main application module (in multi-module setups) or to the single module that builds the Quarkus application. It performs validation and wires your business code to the BPMS APIs at build time.

2. VanillaBP adapter dependencies:<br>
   For each BPMS your application uses, add exactly one corresponding VanillaBP adapter. Adapters are separate Quarkus extensions and belong in the same module which builds the Quarkus application. See [Available BPMS adapters](BPMS-adapters) for the list of adapters and their documentation.

3. `io.vanillabp:vanillabp-quarkus-support`:<br>
   This dependency contains the VanillaBP APIs required for compilation. It must be added to pure [workflow modules](Workflow-modules-in-Quarkus#defining-a-workflow-module) in multi-module setups (see also [this note](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules-in-Quarkus#provide-index-for-workflow-modules)).  
   It keeps workflow modules independent of the concrete BPMS: BPMS-specific APIs are out of reach on purpose, so the hexagonal architecture cannot be violated by accident. The [module's README](https://github.com/vanillabp/adapter-platform-integration/tree/main/quarkus-integration/quarkus-support) lists the APIs it includes.

### Aligning versions: the VanillaBP BOM

All VanillaBP artifacts an application uses are version-managed by `io.vanillabp:vanillabp-bom`. Import it once in the parent POM, next to the Quarkus BOM, and omit the `<version>` of every VanillaBP dependency:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.vanillabp</groupId>
      <artifactId>vanillabp-bom</artifactId>
      <version>2.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

For Gradle use `implementation platform("io.vanillabp:vanillabp-bom:2.0.0")`.

Two things are worth knowing about it:

- **BPMS adapters are not part of the BOM.** Each adapter is released independently of the platform integration, so its dependency carries its own version (see [Available BPMS adapters](BPMS-adapters)).
- **The BOM must never be older than your adapters.** A version managed by your build always wins over the version an adapter needs transitively, and Maven applies this silently, even when it means a downgrade: the build stays green while the application would fail at runtime. Adapters therefore verify the platform version at startup and abort with a message naming the artifacts to raise. Raising the BOM to the version reported fixes it.

## Persisting workflow aggregates

VanillaBP loads and saves your [workflow aggregate](Workflow-aggregates) on your behalf: before the first BPMN task of a started workflow it has to be saved, and every task delivered by the BPMS starts by loading it. Quarkus has no single persistence idiom, so VanillaBP asks the aggregate which one it is written in and serves that:

| The aggregate is | What VanillaBP uses |
|---|---|
| managed by a Panache repository (`PanacheRepository`/`PanacheRepositoryBase`) | that repository |
| managed by a MongoDB Panache repository (`PanacheMongoRepository`/`PanacheMongoRepositoryBase`) | that repository |
| a Panache active record (extends `PanacheEntity`/`PanacheEntityBase` or `PanacheMongoEntity`/`PanacheMongoEntityBase`) | the entity manager respectively Panache's operations |
| managed by a Spring Data repository (extension `quarkus-spring-data-jpa`) | that repository |

A repository for the aggregate wins over the aggregate being an active record, and Spring Data answers last. Nothing has to be configured for this: the decision is made at build time on the Jandex index, and the build log names the idiom and the repository chosen per aggregate. Mind that classes of a workflow module in its own Maven module have to be indexed (see [workflow modules in Quarkus](Workflow-modules-in-Quarkus)), otherwise the repository is invisible.

Anything else is yours to provide: a CDI bean implementing `io.vanillabp.integration.spi.AggregatePersistenceAware<MyAggregate>` (see [aggregate persistence](Workflow-aggregates#aggregate-persistence)). Such a bean **always wins** over the built-in ones, which is also the way to change what saving means for one aggregate while all others keep the default.

Two situations end the build instead of picking something:

- two repositories manage the same aggregate, so keep one of them or write the `AggregatePersistenceAware` deciding it,
- the aggregate uses none of the idioms above, and the message names what was looked for plus where to read about each of them.

VanillaBP calls your persistence from its own threads as well: a task delivered by the BPMS arrives on an adapter thread, and the second phase of a workflow start runs on the outbox dispatcher's thread. On both, VanillaBP opens a JTA transaction and activates the CDI request context before calling you, so an entity manager works there the same way it does in your REST endpoint. Applications written against version 1 or against an earlier 2.0 snapshot may carry a `@Transactional` on their persistence for exactly this reason; it can go.

**A relational database is not required.** Quarkus always brings JTA, so a transaction is available even in an application without any data source - and what that transaction covers depends on the store:

- **MongoDB Panache** takes part in it: writing an entity inside the transaction makes Panache start a MongoDB transaction and bind its session to it, and VanillaBP's outbox and delivery log write through the same session, so the aggregate, the outbox entry and the delivery record commit together. MongoDB transactions need the deployment to be a **replica set** (a single-node one is enough); on a standalone server the first write inside a transaction fails, and VanillaBP warns about that at startup.
- **A storage you bring yourself** - an event store, a ledger, a message producer, a service behind an API - is not covered by JTA at all. Implement `io.vanillabp.integration.spi.TransactionRunner` and contribute it as a bean, and VanillaBP opens, commits and rolls back your unit of work instead of the empty JTA one; with several kinds of persistence in one application, attribute them per aggregate with `TransactionRunnerAware` beans. The [workflow-aggregates page](Workflow-aggregates) shows both shapes and states what the guarantees shrink to where no transaction covers a store.

The ID of the aggregate is read by reflection: a member annotated with `@Id`, `@EmbeddedId` or `@BsonId`, otherwise one named `id`. That is also the name adapters storing the ID in the BPMS use for their variable (e.g. Camunda 8), so an aggregate whose ID property is called `loanRequestId` shows up under that name in the BPMS.

## Configure the transaction outbox

Adapters connecting to a *remote* BPMS (e.g. a SaaS offering) cannot take part in your application's local database transaction. To avoid inconsistencies (like a workflow started in the BPMS without the corresponding [workflow aggregate](Workflow-aggregates) being persisted), VanillaBP starts such workflows in two phases and schedules the second phase through a *transaction outbox*: an entry written in the same local (JTA) transaction as the workflow aggregate and processed reliably after the commit, even if the application crashes and is restarted in between.

The **embedded** engine Camunda 7 uses the same path, although it could join your transaction: an operation which loses a concurrency conflict cannot be repeated inside the caller's transaction, and repeating only the engine part would advance the workflow while your data rolls back. An application on Camunda 7 therefore needs an outbox as well (see the [adapter's wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Transactional-behavior)).

This works out of the box:

- **JDBC** (`quarkus-agroal` plus a JDBC driver extension): entries are stored in the table `VANILLABP_PHASE_TWO_OUTBOX` (created automatically).
- **MongoDB** (`quarkus-mongodb-client` incl. `quarkus.mongodb.database`): entries are stored in the collection `vanillabp-phase-two-outbox`.

The `quarkus-scheduler` extension is *not* required for the outbox's background processing.

The outbox is selected **per workflow aggregate**: the entry always rides the transaction persisting the aggregate, and the availability of a required outbox is validated **at startup** (if the first-priority adapter of a process needs the two-phase start and no outbox can be resolved, the application fails to boot with a message naming the remedies). If several outboxes are active in one application (e.g. mixed persistence during a migration), attribute each aggregate to its outbox via CDI beans implementing `io.vanillabp.integration.spi.PhaseTwoOutboxAware<MyAggregate>`. Unlike Spring Boot, where the aggregate's Spring Data repository decides it, the attribution of an aggregate to an outbox is explicit here: a Quarkus application may store its aggregate in ways the platform never sees, so VanillaBP does not derive the transaction domain from the persistence it picked.

The outbox can be tuned using these properties (defaults shown):

```yaml
vanillabp:
  outbox:
    # fixed delay between two background polls for unprocessed entries
    # (used for crash recovery and retries; after a commit the entry is
    # dispatched immediately)
    poll-interval: PT10S
    # how long to wait after a failed attempt until the entry is retried
    attempt-frequency: PT30S
    # after how many failed attempts an entry is blocked (manual cleanup required)
    block-after-attempts: 10
    # how long successfully dispatched entries (marked DONE) are kept before
    # they are deleted asynchronously - see "What the outbox guarantees"
    retention: P7D
    # whether to create the outbox table automatically; disable if the
    # database schema is managed manually (e.g. Flyway/Liquibase)
    create-schema: true
    jdbc:
      # disable the JDBC default (e.g. if you define your own outbox)
      enabled: true
      # custom table name (the table is created automatically with this name)
      #table: VANILLABP_PHASE_TWO_OUTBOX
    mongo:
      # disable the MongoDB default (e.g. if you define your own outbox)
      enabled: true
      # custom collection name
      collection: vanillabp-phase-two-outbox
```

Applications using another persistence technology (or an existing outbox infrastructure) can define their own CDI bean implementing `io.vanillabp.integration.spi.PhaseTwoOutbox`. Assigning an outbox to specific aggregates is required as soon as several outboxes exist, and it is the way to isolate a *high-load process* onto a dedicated store: define a bean implementing `PhaseTwoOutboxAware<MyAggregate>` returning the outbox to use (the implementation with the most specific aggregate class wins, like for aggregate persistence). Every outbox instance needs its **own** store (table/collection): two dispatchers polling the same store would compete and double-dispatch.

A custom store persists what the call carries and nothing more: the operation NAME (`call.operation()`), the workflow module, the BPMN process, the serialized aggregate ID, the optional adapter ID, the arguments and the idempotency key. It never interprets any of them - at dispatch time it hands the persisted values back to VanillaBP's router, which resolves the operation. Operation names may be namespaced (`my-extension:NOTIFY`) because extensions contribute operations of their own, so store the name as text of at least 255 characters.


### What the outbox guarantees

- **Every scheduled operation carries an idempotency key** the store enforces as unique, so scheduling the same operation twice is a no-op. Starting a workflow is keyed by workflow module, BPMN process and aggregate ID, so there is one workflow per aggregate, no matter how often the start is scheduled. Correlating a message is keyed only if you pass a correlation ID (without one, the same message may legitimately be correlated again).
- **Dispatched entries are marked DONE, not deleted.** They are removed asynchronously after `vanillabp.outbox.retention` (7 days by default), which keeps the deduplication window open well beyond the dispatch itself. Shorten it if the store grows too much; do not set it to zero.
- **Dispatch is at-least-once.** A crash between the BPMS accepting an operation and the entry being marked DONE makes the entry be dispatched again after the restart. For workflow starts VanillaBP probes the recorded BPMS first and consumes the entry if the workflow is already known, which makes a duplicate start unlikely. The window is minimized, not closed, so never build on exactly-once semantics. Your `@WorkflowTask` methods should be idempotent anyway (see [Workflow tasks](Workflow-tasks)).
- **Entries that keep failing are blocked** after `block-after-attempts` attempts and then need manual attention. Monitoring the outbox store for blocked entries is an operations duty.
- **A failure the BPMS answers the same way every time is blocked right away.** An adapter may report a failure as permanent (`MigratableProcessService.isPhaseTwoFailureRepeatable`), for instance a command Camunda 7 rejects as invalid. Repeating such an operation gains nothing, so the entry is blocked after the first attempt and logged as an error naming the operation. Everything else stays repeatable, which is what makes losing a concurrency conflict survivable.

## What VanillaBP remembers about delivered tasks

The inbound counterpart of the outbox: a remote BPMS may hand the same task out again, and VanillaBP records what
it processed so a repeated delivery is answered from that record instead of running the handler twice (see
[Workflow tasks](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)). The store is picked per
workflow aggregate, exactly like the outbox, so a record always rides the aggregate's own transaction:

- With `quarkus-agroal` the records live in a table `VANILLABP_TASK_DELIVERY`. The connection is acquired within
  the running JTA transaction, so it is enlisted there.
- With `quarkus-mongodb-client` they live in a collection `vanillabp-task-deliveries` of
  `quarkus.mongodb.database`, keyed by the delivery. MongoDB is no JTA resource here, so a record is written
  immediately and removed again when the transaction does not commit, the same best-effort compensation the MongoDB
  outbox does.
- The store settings are the outbox' ones: `vanillabp.outbox.create-schema` decides whether VanillaBP creates table
  respectively index itself, `vanillabp.outbox.retention` how long a record is kept, and
  `vanillabp.outbox.jdbc.enabled` / `.mongo.enabled` switch the defaults off.
- Any other persistence is served by a bean of your own implementing
  `io.vanillabp.integration.spi.TaskDeliveryLog`, assigned to aggregates via
  `io.vanillabp.integration.spi.TaskDeliveryLogAware<MyAggregate>`. With both defaults active in one application
  that assignment is required, for the same reason the outbox needs it. Without any
  store the startup says that deliveries are not deduplicated and names the way out.


## Configure the adapters

Each BPMS used by the application is configured as a named adapter below `vanillabp.adapters`. The key is the **adapter ID**, naming one *instance* of a BPMS; its `type` names the [BPMS adapter](BPMS-adapters) serving it.

### Zero configuration: the classpath IS the configuration

An application with **one BPMS adapter extension and one workflow module needs no `vanillabp.*` property at all**. Everything VanillaBP could derive itself, it derives:

- the **adapter**: the single adapter type found in the classpath becomes the one configured adapter (its ID is the adapter type) and, being the only one, the prioritized adapter;
- the **workflow module**: every module found in the classpath (a `META-INF/workflow-module` descriptor) is known without a section of its own;
- the **BPMN location**: see [the resources-location convention](Workflow-modules#where-vanillabp-looks-for-bpmn-files).

Only settings the BPMS itself needs (e.g. the address of a remote cluster) have to be written, and they live in the adapter's own section:

```yaml
vanillabp:
  adapters:
    camunda8:                               # the ID names the adapter type ...
      rest-address: http://localhost:8080   # ... only the BPMS' own settings remain
```

The conventions at work:

- **The adapter's type defaults to its ID.** `vanillabp.adapters.<id>.type` is only required for a *custom* adapter ID (`old-bpms`, `c7-legacy`, …) which does not match an adapter type. Custom IDs are what makes several instances of the same BPMS possible, and they can never be derived, so they always need their `type`.
- **A single configured adapter is the prioritized adapter.** `vanillabp.prioritized-adapters` may be omitted as long as exactly one adapter is configured.

*Quarkus limitation (only relevant for CUSTOM adapter IDs):* a section has to carry **at least one property**. Quarkus' configuration binder derives the configured IDs from the property *names* below `vanillabp.adapters`, so an entry without any property (`my-c7:` or `my-c7: {}`) contributes no name and is dropped silently. The ID never reaches VanillaBP, which therefore cannot point at the real cause and appends a note explaining exactly this to its guiding messages. Since an ID which *is* an adapter type is derived from the classpath anyway, this only affects custom IDs, and those need their `type` in any case:

```yaml
vanillabp:
  adapters:
    my-c7:
      type: camunda7
```

### Several BPMS: naming the order is the whole configuration

With several adapter extensions in the classpath VanillaBP never guesses which one starts new workflows, but as long as the adapter IDs *are* adapter types, naming the order is all it takes:

```yaml
vanillabp:
  prioritized-adapters:
    - camunda8    # new workflows start here
    - camunda7    # existing workflows complete here
```

The adapter sections are derived from that list. Anything deviating from the convention has to be written down: a custom ID needs its `type`, and two IDs of the same type have to be distinguishable (what that means is decided by [the adapter](BPMS-adapters), e.g. separate databases or separate cluster endpoints).

### Several BPMS: explicit IDs and priorities

The order in which adapters are used is defined by `vanillabp.prioritized-adapters`, overridable per workflow module and per single workflow, where the most specific non-empty list wins. New workflows always start in the first adapter, existing workflows are located by asking the adapters in priority order (cached after the first successful election). That is what enables [BPMS migration](BPMS-migration) scenarios without touching business code.

```yaml
vanillabp:
  prioritized-adapters:
    - camunda8    # new workflows start here
    - legacy      # existing workflows complete here
  adapters:
    camunda8:
      rest-address: http://localhost:8080   # ID = type, so 'type' can be omitted
    legacy:
      type: camunda7    # a custom ID needs its type
      # optional: do not abort booting if deployment to this (non-first-priority)
      # BPMS fails, e.g. because the old BPMS is temporarily unreachable during
      # a migration; 'fail' (the default) aborts booting
      deployment-failure: warn
```

Adapter-specific settings (e.g. the connection to a remote BPMS) live in the SAME
section: each adapter contributes its own keys to `vanillabp.adapters.<id>.*` (see
[your adapter's wiki](BPMS-adapters) for its keys). There is no separate
per-adapter namespace.
Adapter properties which vary by scope may additionally be configured per workflow
module (`vanillabp.workflow-modules.<module>.adapters.<id>.<key>`) and per workflow
(`vanillabp.workflow-modules.<module>.workflows.<bpmnProcessId>.adapters.<id>.<key>`).
The most specific configured value wins.

*Note:* `deployment-failure: warn` only takes effect for adapters which are *not* first in the priority list, neither for the workflow module nor for any of its workflows. A failing deployment of an adapter being first priority anywhere always aborts booting, since new workflows could not be started otherwise.

### Migrating a single workflow (workflow-level overrides)

The prioritized adapters can be overridden for a single workflow (BPMN process) of a workflow module. This is the way to migrate one process to a new BPMS while the rest of the module stays:

```yaml
vanillabp:
  prioritized-adapters:
    - camunda7
    - camunda8
  workflow-modules:
    loan-approval:
      prioritized-adapters:
        - camunda7    # the module still runs on Camunda 7...
        - camunda8
      workflows:
        RiskAssessment:
          prioritized-adapters:
            - camunda8    # ...but new 'RiskAssessment' workflows start in Camunda 8
            - camunda7
```

Two things happen automatically:

- **Deployment union:** the workflow module's resources are deployed to every adapter named at the module level *or* at any workflow level (each such adapter receives the module's full resources, because deployment is file-granular while the election is process-granular). An adapter named only for a single workflow therefore still gets the deployment it needs to start that workflow.
- **Validation:** a workflow ID configured below `workflows` which matches no executable BPMN process of the module does not prevent booting (the BPMN may arrive later during a migration) but is reported by a startup warning naming the known BPMN process IDs. A workflow-level `prioritized-adapters` entry referencing an unknown adapter ID aborts booting, like on the other levels.

### BPMN resources

On startup VanillaBP reads all `.bpmn` files below each workflow module's configured
resources location, wires them to the business code and deploys them to every
prioritized adapter's BPMS, exactly like on Spring Boot. Quarkus specifics:

- Only **classpath** locations are supported (e.g. `classpath:processes/loan-approval`):
  the BPMN files are indexed at build time because a packaged Quarkus application
  cannot scan patterns like `**/*.bpmn` at runtime. A `file:` location fails the
  startup with a guiding message.
- In dev mode changes to existing BPMN files trigger a hot reload; **adding a new**
  BPMN file requires a restart.
- Workflow processing starts before the application serves traffic (Quarkus'
  `StartupEvent`), whereas Spring Boot starts it once the application is fully ready
  (`ApplicationReadyEvent`). On graceful shutdown both platforms stop workflow
  processing of extensions and adapters in reverse start order.

### Overriding configuration via environment variables

All `vanillabp.*` properties can be overridden by environment variables (e.g. `VANILLABP_ADAPTERS_CAMUNDA8_DEPLOYMENT_FAILURE=warn`). One limitation applies on all platforms: an environment variable can only **override** an adapter or workflow module already declared in a configuration file. It cannot **introduce** a new entry whose ID contains dashes or dots, because the binder cannot reconstruct the ID from the variable's name (`C8_CLOUD` could mean `c8-cloud`, `c8.cloud` or a nested key). Instead of silently ignoring such a variable, VanillaBP fails the startup with a message naming the variable, the configured IDs and the fix: declare the ID in a configuration file (e.g. `vanillabp.adapters.<id>.type`) and use environment variables to override its values.
