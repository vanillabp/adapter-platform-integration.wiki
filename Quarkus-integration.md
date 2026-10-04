This section explains the minimum you need to know to get VanillaBP running in a Quarkus project: structure and dependencies, no theory.

1. [Choose an appropriate project structure](#choose-an-appropriate-project-structure)<br>
   VanillaBP works for both monolithic applications and microservices. It scales from small, single-module projects to large, multi-module Maven or Gradle builds. The chosen setup determines which dependencies are required.
1. [Add the required dependencies to the correct Maven/Gradle modules](#add-the-required-dependencies-to-the-correct-mavengradle-modules)<br>
   VanillaBP provides a small set of dependencies, each with a clearly defined purpose. Add each of them where it belongs.
1. [Persisting workflow aggregates](#persisting-workflow-aggregates)<br>
   VanillaBP saves and loads your aggregate on your behalf. Panache (JPA and MongoDB, repository and active record) and Spring Data repositories are served out of the box; any other persistence is a bean of yours.
1. [Configure the transaction outbox](#configure-the-transaction-outbox)<br>
   Required only for adapters of remote BPMS: VanillaBP uses a transaction outbox to start workflows reliably. It works out of the box and can be tuned via `vanillabp.outbox.*` properties.
1. [What VanillaBP remembers about delivered tasks](#what-vanillabp-remembers-about-delivered-tasks)<br>
   The delivery log which answers a repeated delivery instead of running your handler again, and the little it asks of you.
1. [Creating the tables with Liquibase or Flyway](#creating-the-tables-with-liquibase-or-flyway)<br>
   The four tables VanillaBP owns, written out for a project which manages its schema itself, and what the same switch means on MongoDB.
1. [Configure the adapters](#configure-the-adapters)<br>
   Each BPMS used gets a section below `vanillabp.adapters`. Optional settings cover the behavior on deployment failures and resilience against temporarily unavailable BPMS.
1. [Building a native image](#building-a-native-image)<br>
   What a native build changes, and the page which carries the detail.

## Choose an appropriate project structure

VanillaBP supports business process applications built as a monolith or as microservices. Both approaches work for single-module setups as well as for large, multi-module Maven or Gradle projects.

If you use multiple modules, you typically separate *workflow modules* from the main Quarkus application. You find concrete examples on the [workflow modules](Workflow-modules-in-Quarkus#defining-a-workflow-module) page.

To increase decoupling, each workflow module can provide its own configuration files (YAML and/or `.properties`) named after the [workflow module ID](Workflow-modules#workflow-module-id). These files are automatically loaded and merged into the Quarkus configuration as **defaults**: whatever the application configures wins over them, `application.yaml` and its profile variants included. Profile-specific variants (e.g. `loan-approval-prod.yaml`) are supported as well. In multi-module projects, the configuration files can be placed in a subdirectory named after the workflow module ID (e.g. `loan-approval/loan-approval.yaml`), following the same convention used for all other workflow module resources.

The key principle: place everything a workflow module needs into its own configuration files. The `application.yaml` should only contain values that are truly cross-cutting — such as database settings, server configuration, or VanillaBP adapter definitions. Module-specific properties like endpoint URLs, timeouts, or feature flags belong in the module's own files. This way, the workflow module increasingly becomes a self-contained application within the application. See [Configuration](Workflow-modules-in-Quarkus#configuration) for details and precedence rules.

## Add the required dependencies to the correct Maven/Gradle modules

Depending on your project structure, you need to add the following dependencies.

1. `io.vanillabp:vanillabp-quarkus-integration`:<br>
   This is the core VanillaBP Quarkus extension. Add it to the main application module (in multi-module setups) or to the single module that builds the Quarkus application. It performs validation and wires your business code to the BPMS APIs at build time.

1. VanillaBP adapter dependencies:<br>
   For each BPMS your application uses, add exactly one corresponding VanillaBP adapter. Adapters are separate Quarkus extensions and belong in the same module which builds the Quarkus application. See [Available BPMS adapters](BPMS-adapters) for the list of adapters and their documentation.

1. `io.vanillabp:vanillabp-quarkus-support`:<br>
   This dependency contains the VanillaBP APIs required for compilation. It must be added to pure [workflow modules](Workflow-modules-in-Quarkus#defining-a-workflow-module) in multi-module setups (see also [this note](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules-in-Quarkus#provide-index-for-workflow-modules)).
   It keeps workflow modules independent of the concrete BPMS: BPMS-specific APIs are out of reach on purpose, so the hexagonal architecture cannot be violated by accident. The [module's README](https://github.com/vanillabp/adapter-platform-integration/tree/main/quarkus-integration/quarkus-support) lists the APIs it includes.
   It also brings the [integration SPI](Integration-SPI) along, the interfaces your application may implement where VanillaBP needs something only your application knows, aggregate persistence above all.

### If the extension is missing, Quarkus reports it, not VanillaBP

The `ProcessService` beans your business code injects are generated by
`vanillabp-quarkus-integration` while Quarkus augments your application. Leave that dependency out
of the module which builds the application, and the build fails during CDI validation with a message
of Quarkus:

```
Build step io.quarkus.arc.deployment.ArcProcessor#validate threw an exception:
jakarta.enterprise.inject.UnsatisfiedResolutionException: Unsatisfied dependency for type
io.vanillabp.spi.process.ProcessService<...> and qualifiers [@Default]
	- injection target: <your workflow service>#processService
```

There is nothing of VanillaBP on the classpath then which could say more: `vanillabp-quarkus-support`
is a plain library, so that a workflow module stays free of platform infrastructure, and Quarkus
extensions belong to the application. Add the two dependencies above to the application module, the
core extension and one adapter per BPMS. An application which HAS the core extension but no adapter
gets a message of VanillaBP instead, see [Available BPMS adapters](BPMS-adapters#what-happens-if-you-forget-the-adapter).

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

Which patch releases of the 2.0 line exist is listed on
[Maven Central](https://central.sonatype.com/artifact/io.vanillabp/vanillabp-bom/versions).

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

Phase two is a moment, not a kind of call: phase one is your transaction and phase two is everything which runs after its commit. A call to a BPMS is one kind of phase-two work, and an operation an [extension](Extensions) registered for itself is another. Both are written into the same outbox, in the same transaction, and both run once it committed.

The **embedded** engine Camunda 7 uses the same path, although it could join your transaction: an operation which loses a concurrency conflict cannot be repeated inside the caller's transaction, and repeating only the engine part would advance the workflow while your data rolls back. An application on Camunda 7 therefore needs an outbox as well (see the [adapter's wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Transactional-behavior)).

This works out of the box:

- **JDBC** (`quarkus-agroal` plus a JDBC driver extension): entries are stored in the table `VANILLABP_PHASE_TWO_OUTBOX`, the payload of an entry which carries one in `VANILLABP_PHASE_TWO_OUTBOX_PAYLOAD`, and which node removes the old rows of a store tonight in `VANILLABP_HOUSEKEEPING`. All three tables are created automatically and all three belong to `io.vanillabp:vanillabp-schema`. It is the store a Spring Boot application on JPA runs as well, written once for the two platforms. A payload is deleted when its entry is dispatched, and again with the entry itself once `vanillabp.outbox.retention` passed. An entry which still waits, or which is blocked, keeps its payload for as long as it is in the table. What the housekeeping deletes by age is a payload no entry names any more, which is what a write that never committed leaves behind.
- **MongoDB** (`quarkus-mongodb-client` incl. `quarkus.mongodb.database`): entries are stored in the collection `vanillabp-phase-two-outbox`, and the payload of an entry which carries one in `vanillabp-phase-two-outbox-payloads`. Both collections are VanillaBP's own, and MongoDB creates a collection with the first write, so neither has to exist beforehand; `vanillabp.outbox.create-schema` decides whether the indexes they are read by are created at startup. A payload is deleted when its entry is dispatched, and again with the entry itself once `vanillabp.outbox.retention` passed. An entry which still waits, or which is blocked, keeps its payload for as long as it is in the collection. What the housekeeping deletes by age is a payload no entry names any more, which is what a write outside a MongoDB transaction leaves behind when that transaction does not commit. A backup should cover both collections, because an entry restored without its bytes cannot be dispatched.

The `quarkus-scheduler` extension is *not* required for the outbox's background processing.

The outbox is selected **per workflow aggregate**: the entry always rides the transaction persisting the aggregate, and the availability of a required outbox is validated **at startup** (if the first-priority adapter of a process needs the two-phase start and no outbox can be resolved, the application fails to boot with a message naming the remedies).

An application with **two persistences** - a relational database and MongoDB, as during a migration or in a workflow module holding one aggregate of each - has both defaults active, and VanillaBP attributes them along the persistence it resolved for an aggregate: a Panache or Spring Data aggregate is served by the JDBC outbox, a MongoDB Panache one by the MongoDB outbox. Nothing has to be configured for that, and a single default clearly not matching an aggregate ends the boot rather than writing entries next to it instead of into its transaction.

Two cases stay yours: an aggregate persisted by an `AggregatePersistenceAware` of your own, where the platform cannot know which store its transaction reaches, and an aggregate you want served by an outbox of your own. Both are answered by a CDI bean implementing `io.vanillabp.integration.spi.PhaseTwoOutboxAware<MyAggregate>`, which wins over the attribution.

The outbox can be tuned using these properties (defaults shown):

```yaml
vanillabp:
  outbox:
    # the longest the background poller sleeps while nothing is due. It is a
    # cap and not a rhythm: the poller asks the store when its earliest
    # unfinished entry is due and sleeps until exactly that moment, and after a
    # commit the entry is dispatched at once. Raise it and an application
    # waiting in a timer stops asking its database at all - see "How late an
    # entry can be dispatched"
    poll-interval: PT10S
    # the distance to the FIRST retry after a failed attempt; every further
    # attempt doubles it until max-attempt-frequency is reached
    attempt-frequency: PT30S
    # the longest distance the growing backoff reaches, so a BPMS which comes
    # back is noticed within it however long it was away
    max-attempt-frequency: PT5M
    # after how many failed attempts an entry is blocked (manual cleanup
    # required); fifty of them span an outage of about four hours
    block-after-attempts: 50
    # how long an entry may wait for a BPMS which does not report its
    # workflow yet, counted from the moment it was written; such a wait uses
    # no attempts. Not set by default, which means the time the attempts above
    # take, about four hours
    # wait-for-visibility-at-most: PT4H
    # how many entries a store dispatches at the same time; the workflow
    # aggregate decides which thread takes an entry, so two operations of one
    # workflow keep their order while different workflows travel at once. The
    # JDBC store and the MongoDB store both read it
    dispatch-threads: 4
    # how long successfully dispatched entries (marked DONE) are kept before
    # they are deleted asynchronously - see "What the outbox guarantees"
    retention: P7D
    housekeeping:
      # when the outbox removes what it does not need any more: the dispatched
      # entries whose retention passed and the payloads no entry names. Inside
      # the window it works off as much as fits, outside it neither costs
      # anything - see "When the outbox throws things away"
      start: 04:00
      end: 05:00
      # the zone the two times above are read in. Unset means the zone of the
      # JVM, and a JVM standing on UTC without this key is warned once at the
      # startup - it starts either way
      #zone: Europe/Vienna
    # whether to create what the outbox reads automatically - both tables,
    # or both collections on MongoDB, and the indexes on them; disable if
    # the database schema is managed manually (e.g. Flyway/Liquibase). On
    # JDBC both tables are then checked at startup instead
    create-schema: true
    jdbc:
      # disable the JDBC default (e.g. if you define your own outbox)
      enabled: true
      # custom table name (the table is created automatically with this name)
      #table: VANILLABP_PHASE_TWO_OUTBOX
      # custom table name for the payloads; unset it follows the table above
      #payload-table: VANILLABP_PHASE_TWO_OUTBOX_PAYLOAD
      # custom name of the table the records of processed task deliveries
      # live in; unset it is VANILLABP_TASK_DELIVERY, and unlike the payloads
      # it does not follow a renamed outbox
      #delivery-table: VANILLABP_TASK_DELIVERY
      # custom name of the table the housekeeping takes its claim in; unset it
      # is VANILLABP_HOUSEKEEPING, and like the deliveries it does not follow a
      # renamed outbox
      #housekeeping-table: VANILLABP_HOUSEKEEPING
    mongo:
      # disable the MongoDB default (e.g. if you define your own outbox)
      enabled: true
      # custom collection name
      collection: vanillabp-phase-two-outbox
      # custom collection name for the payloads; unset it follows the collection above
      #payload-collection: vanillabp-phase-two-outbox-payloads
      # custom name of the collection the records of processed task
      # deliveries live in
      delivery-collection: vanillabp-task-deliveries
      # custom name of the collection the housekeeping takes its claim in
      housekeeping-collection: vanillabp-housekeeping
```

The store of the payloads is named after the outbox it belongs to. Where you set no name for it,
VanillaBP appends `_PAYLOAD` to the table name and `-payloads` to the collection name. A renamed
outbox therefore renames the payloads with it. That is what two applications on one schema need: they
keep themselves apart by the outbox name, and if the payloads stayed behind, the housekeeping of one
would delete rows of the other.

Each of these names has to be a name of its own. The outbox, the payloads behind it and the
[records of delivered tasks](#what-vanillabp-remembers-about-delivered-tasks) lie in the same database, so
where two keys name one table or one collection the startup ends and says which two they are. Table names
are compared in capitals, the way a relational database looks them up; collection names are compared the
way you wrote them.

Applications using another persistence technology (or an existing outbox infrastructure) can define their own CDI bean implementing `io.vanillabp.integration.spi.PhaseTwoOutbox`. Assigning an outbox to specific aggregates is required as soon as several outboxes exist, and it is the way to isolate a *high-load process* onto a dedicated store: define a bean implementing `PhaseTwoOutboxAware<MyAggregate>` returning the outbox to use (the implementation with the most specific aggregate class wins, like for aggregate persistence). Every outbox instance needs its **own** store (table/collection): two dispatchers polling the same store would compete and double-dispatch.

A custom store persists what the call carries and nothing more: the operation NAME (`call.operation()`), the workflow module, the BPMN process, the serialized aggregate ID, the optional adapter ID, the arguments and the idempotency key. It never interprets any of them - at dispatch time it hands the persisted values back to VanillaBP's router, which resolves the operation. Operation names may be namespaced (`my-extension:NOTIFY`) because extensions contribute operations of their own, so store the name as text of at least 255 characters.

### When the outbox throws things away

Two kinds of row leave the store: the entries which were dispatched longer ago than
`vanillabp.outbox.retention`, and the payloads no entry names any more. Both used to happen at the end of every
poll, so every application paid for them all day long. They happen in a window at night now,
`vanillabp.outbox.housekeeping.start` to `.end`, four to five in the morning unless you say otherwise, and inside
that window the store works off as much as fits. Outside it neither costs anything.
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#91-the-housekeeping-gets-a-window-at-night-one-node-per-store-and-it-measures-how-much-fits)

How much fits is not a number you set. The first batch of a night is a thousand rows, VanillaBP measures how long
it took, and the next batch is twice as large while twice that time would still fit in what is left of the window.
A batch which runs past the end halves the size, and the next night starts at half of the largest batch which
fitted, because your database will not be the same at four in the morning tomorrow.

**Only one node house-keeps a store per night.** Two nodes doing it at once would each measure the other's work,
so a node writes a claim into the store's own database - the table `VANILLABP_HOUSEKEEPING`, or the collection
`vanillabp-housekeeping` - and the others leave that store alone until the window closes. The claim is per STORE,
so an application which runs a JDBC outbox and a MongoDB outbox side by side may have them house-kept by two
different nodes.

**A node which is down for the whole window does not house-keep that night.** A pod scaled to zero at night, or
one which is being rolled out just then, simply skips it, and VanillaBP builds no mechanism to catch that up -
what such a mechanism should do would be a guess. The next night takes the backlog with it, and the three meters
below are where you see it happen.

**Three meters say whether the window is wide enough:** `vanillabp.outbox.housekeeping.remaining` is what the
window did not get to, `.removed` is how many rows it took, and `.window.used` is how much of the window it
needed. All three are set when the window closes and stand until the next one closes. Read together: a window
which was used up AND left something behind is a window which is too small, and the answer is to widen it. The
remainder alone would not tell you that - a store with work left may equally well be one which never house-kept,
because the node was down.

**The window is read in a time zone, and an application on UTC is told so once.** A container runs on UTC unless
somebody sets its zone, and "four in the morning" then means four UTC, which in most places is the middle of the
working day. Such an application starts, and VanillaBP warns while it does: the line names the hours the window
really runs at, the zone the JVM stands in, and the two ways to say something else, neither of which needs a new
build - set the zone of the container (`TZ=Europe/Vienna`) or set the environment variable of the property
(`VANILLABP_OUTBOX_HOUSEKEEPING_ZONE=Europe/Vienna`). Write `UTC` there if UTC is what you mean, and the line
goes away. It stays a warning because UTC is the normal case for a container: a refused start would cost you a
deployment, while a window in the wrong zone costs a sweep at an unexpected hour.

### What the outbox guarantees

- **Every scheduled operation carries an idempotency key** the store enforces as unique AMONG THE ENTRIES STILL WAITING for their dispatch, so scheduling the same operation again before the first one reached the BPMS is a no-op. The key says the operation is planned once, not that it ever happened: the same operation after the dispatch is a new one and is carried out. Starting a workflow is keyed by workflow module, BPMN process and aggregate ID, so there is one workflow per aggregate as long as the start is pending; correlating a message is keyed only if you pass a correlation ID (without one, the same message may legitimately be correlated again). The key names its operation, so completing and cancelling one task no longer share it. A workflow start by message is the one deliberate exception: it shares the plain start's key.
- **A younger call may take the place of one still waiting.** The rule above drops the second call, which is what a call naming an operation wants. A call carrying a payload wants the opposite, because the payload is a state and the older entry holds the older one, so such a call may ask to replace the entry instead - see [work for after the commit](Extensions#a-younger-call-takes-the-place-of-one-still-waiting). A store of your own which never learned this keeps the older state and writes a warning naming itself; implement `PhaseTwoOutbox.scheduleReplacingWhatIsStillWaiting` to support it, and never replace an entry a dispatch has already taken. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#68-the-youngest-call-replaces-the-one-still-waiting-and-only-where-it-says-so)
- **A discarded schedule is logged as a warning**, naming what was not planned and both causes VanillaBP cannot tell apart: a repeated dispatch of something which happened already, or a second legitimate operation lost against one still waiting. See [Message correlation](Message-correlation#correlating-from-outside-a-task-handler) for what a loop or a multi-instance activity has to do about it.
- **Dispatched entries are marked DONE, not deleted.** They are removed asynchronously after `vanillabp.outbox.retention` (7 days by default), which keeps them readable for support; it does not extend the deduplication window, which ends with the dispatch. Shorten it if the store grows too much; do not set it to zero. Shortening it no longer costs anything on the inbound side: the records of delivered tasks have `vanillabp.delivery.retention` of their own (see below), which follows this number only where you do not set it.
- **Dispatch is at-least-once.** A crash between the BPMS accepting an operation and the entry being marked DONE makes the entry be dispatched again after the restart. For workflow starts VanillaBP probes the recorded BPMS first and consumes the entry if the workflow is already known, which makes a duplicate start unlikely. The window is minimized, not closed, so never build on exactly-once semantics. Your `@WorkflowTask` methods should be idempotent anyway (see [Workflow tasks](Workflow-tasks)).
- **Entries that keep failing are blocked** after `block-after-attempts` attempts and then need manual attention, see [how long it tries, and how to open a blocked entry again](#how-long-it-tries-and-how-to-open-a-blocked-entry-again). Monitoring the outbox store for blocked entries is an operations duty, and `vanillabp.outbox.blocked` ([the metrics](Observability#the-metrics)) is what to alert on: the gauge of waiting entries falls when one is blocked, so it alone would read as if the backlog had drained.

Both stores of this platform are VanillaBP's own and keep the guarantees above the same way, by the unique
`DEDUP_KEY` respectively dedup field and by the status and attempt count of the entry. A Spring Boot application on
JPA runs the very same JDBC store, written once and shared by the two platforms.
- **A failure the BPMS answers the same way every time is blocked right away.** An adapter may report a failure as permanent (`MigratableProcessService.isPhaseTwoFailureRepeatable`), for instance a command Camunda 7 rejects as invalid. Repeating such an operation gains nothing, so the entry is blocked after the first attempt and logged as an error naming the operation, the workflow module, the BPMN process and the aggregate it belonged to. Everything else stays repeatable, which is what makes losing a concurrency conflict survivable. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#12-a-failure-of-phase-two-is-classified-by-the-adapter-and-judged-by-the-core)

### How late an entry can be dispatched

The poll interval used to be the answer to that, and it is not any more. The poller asks its store when the
earliest entry it still owes something to is due and sleeps until exactly that moment, so an entry goes out at its
due time whatever `poll-interval` says. After a commit it goes out at once, as it always did. What the interval
bounds is one case only: work a node wrote down before it went away. Nothing tells the other nodes about that row,
because the node which writes an entry dispatches it itself, and the cap is what makes somebody look anyway (see
[running more than one node](Running-more-than-one-node#a-node-which-goes-away-may-leave-work-behind)).

So the number is a cost dial rather than a latency dial. Left at ten seconds an application keeps exactly the
timing it always had. Set to ten minutes, an application with nothing to do pays one small query per store every
ten minutes instead of 8640 polls a day, and the only thing it gives up is how soon the work of a node which died
is picked up. Setting it back to seconds because an entry looked late is the one move which buys nothing: that
entry was waiting for its own due time, not for the poller.

When you move it, the startup log says what else is still awake, and it is worth reading before concluding that
the database has gone quiet. The retention cleanup of the task-delivery records still looks once an hour, and only
after a delivery was recorded. The gauge which counts the entries waiting in an outbox asks for them while your
monitoring scrapes, at most once per `vanillabp.metrics.gauge-cache`. And what an adapter does to find work for
your handlers is that adapter's own business, which its own documentation explains.

### How long it tries, and how to open a blocked entry again

A failed dispatch is retried at a growing distance: `attempt-frequency` for the first retry, doubled for every
attempt after it, capped at `max-attempt-frequency`. With the defaults that is thirty seconds, then a minute, two,
four, and five minutes from there on, fifty attempts in total, which is close to four hours of trying. The numbers
answer two questions at once. The cap says how long after a BPMS comes back the first entry reaches it, five
minutes at worst, and the attempts say which outage the store survives without anybody's help - four hours is a
cluster upgrade, and that is the length they were chosen for. An application whose BPMS is taken down longer than
that raises `block-after-attempts` before the maintenance rather than after it.

An entry a node has claimed is held by that node, and the hold outlives the distance above. A poll claims an entry
by writing down which node took it and how long the claim lasts, one `attempt-frequency`, and from the claim on the
node pushes that moment along until the dispatch is over. The pushing begins at the claim and not at the dispatch,
because an entry waits for the thread its aggregate travels on first, and a wait longer than the claim would hand
the entry to the next poll. So an operation which queues for its thread and then needs a minute against a slow BPMS
is carried out once, not once per `attempt-frequency`, and no second node picks it up meanwhile. When the node
carrying it disappears, nothing pushes the moment along any more, the claim runs out and the next poll of any node
takes the entry over - which is the recovery that was always there, with a deadline of its own instead of one tied
to the retry distance.

**`block-after-attempts` counts attempts, not claims.** An attempt is counted when it ENDED, with whatever it
ended with, so an entry travelling for a long time spends nothing of the budget and an entry which keeps failing
spends one per failure. A slow BPMS is therefore never the reason an entry is blocked. In the table the columns
are `LEASED_BY` and `LEASED_UNTIL`, in the MongoDB collection the fields `leasedBy` and `leasedUntil`, and both
are empty as long as nobody holds the entry.

The growing distance applies to a dispatch which FAILED. An entry whose workflow the BPMS has not made searchable
yet is a different case and gets a due time of its own, which is the adapter's window and not this backoff.

**Waiting for a read model is not an attempt.** An entry whose workflow the BPMS does not report yet, such as a
Camunda 8 cluster whose exporter is behind, uses none of `block-after-attempts`. It comes back after the adapter's
window as often as needed, and it is blocked only once `wait-for-visibility-at-most` passed since it was written.
That key is not set by default, and then it is the time the attempts take with the growing backoff, about four
hours. So a read model which stopped is given as long as a BPMS which is away. Counting each answer as an attempt
blocked entries after fifty windows, which were eight minutes of a stopped exporter, and those entries did not
come back once the exporter caught up. An entry which was blocked this way says so in its ERROR, with the time it
waited.

**The window is written as the adapter named it, on every store.** It is not read as an upper bound: a window
longer than `attempt-frequency` delays the entry, and a shorter one brings it forward. The adapter knows when its
BPMS can answer, and asking earlier than that only asks in vain. So
the same adapter answers the same way whichever store you chose, here and on Spring Boot, which is what lets an
adapter's documentation name a number at all. What a store adds on top is the poll it takes to pick a due entry
up, at most `poll-interval`.

A blocked entry stays in the store, and the retention never touches it: that one deletes entries which are DONE.
The reason is that the operation still has to happen, so an entry deleted unfinished is a workflow which quietly
never went on. What a blocked entry does NOT do any more is stand in the way of its own repetition. Blocking
releases the deduplication key, exactly as a dispatched entry releases it, so the application can plan that
operation again and the new attempt is an entry of its own. Whoever repairs the blocked row therefore has to expect
a second row for the same operation - and the counter `vanillabp.outbox.discarded` no longer rises for this case,
because there is nothing left to discard.

The payload of a blocked entry stays with it. The retention counts at the entry: it deletes a dispatched entry
together with the bytes that entry named, and it never takes the bytes of an entry which is still waiting or
blocked. An entry reopened weeks later therefore carries the state its caller planned it with. What is deleted by
age is a payload no entry names any more, which is what a write that never committed leaves behind.

Keeping those bytes costs something while the entry stays blocked. Before the housekeeping removes a payload by
age it asks the entries whether one of them still names it, and it asks them in the database: one statement per
batch, and nothing of either set travels through your application. On MongoDB the entries are joined with a
`$lookup` over the index which covers the reference inside the entry document. On a relational database the
outbox table carries a column `PAYLOAD_REFERENCE` with an index over it, so the question is a lookup there too.
Measured on PostgreSQL 16.15 on 2026-09-25 with a hundred blocked entries, one pass took 1 ms whether ten
thousand dispatched entries lay beside them or a million; with ten thousand blocked entries it took 20 ms. Repairing the blocked entries is what
makes that go away, and it was the right thing to do anyway.

Once the cause is gone, the way back is a statement which sets the entry open and due again:

```sql
UPDATE VANILLABP_PHASE_TWO_OUTBOX
   SET STATUS = 'OPEN', ATTEMPTS = 0, LEASED_BY = NULL, LEASED_UNTIL = NULL,
       NEXT_ATTEMPT_AT = CURRENT_TIMESTAMP
 WHERE ID = '...';
```

`ATTEMPTS` has to go back to zero as well, since the dispatcher only picks up entries whose attempts are still
below `block-after-attempts`, and the claim has to be cleared, since no poll takes an entry somebody is holding -
a blocked entry usually holds none, but one whose node died in the middle of dispatching it does. In the MongoDB
collection the fields are named `status`, `attempts`, `nextAttemptAt`, `leasedBy` and `leasedUntil`. Nothing tells the poller about your statement, so the entry goes out at the next wake-up, which
is at most `poll-interval` away (see [how late an entry can be dispatched](#how-late-an-entry-can-be-dispatched));
restarting the node is the way to have it picked up at once.

Reopening is where at-least-once gets real. An entry may be blocked because the BPMS answered too late rather than
not at all, and then the reopened dispatch carries the operation there a second time. The idempotency key says
nothing about that: it is about scheduling an operation once, not about whether it ever arrived. What carries the
case is what carries it everywhere else. A workflow start probes the recorded BPMS and consumes its entry where
the workflow is already there, and completing a task which is completed already is a warned no-op. A message
correlation is the operation where a repetition can really do the work a second time, so an entry carrying one is
the entry to read before you reopen it.

Editing the store is the supported way today. A user interface which does this without a database client is
planned.

## What VanillaBP remembers about delivered tasks

The inbound counterpart of the outbox: a remote BPMS may hand the same task out again, and VanillaBP records what
it processed so a repeated delivery is answered from that record instead of running the handler twice (see
[Workflow tasks](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)). The store is picked per
workflow aggregate, exactly like the outbox, so a record always rides the aggregate's own transaction:

- With `quarkus-agroal` the records live in a table `VANILLABP_TASK_DELIVERY`. The connection is acquired within
  the running JTA transaction, so it is enlisted there. Where your database has naming rules,
  `vanillabp.outbox.jdbc.delivery-table` gives the table a name of your own, the way `table` and `payload-table` do
  it for the outbox. The same table answers which BPMS holds a task when you
  complete it, which is what its `TASK_ID` column and the index on it are for.
- With `quarkus-mongodb-client` they live in a collection `vanillabp-task-deliveries` of
  `quarkus.mongodb.database`, keyed by the delivery. Where your database has naming rules,
  `vanillabp.outbox.mongo.delivery-collection` gives the collection a name of your own, the way `collection` and
  `payload-collection` do it for the outbox. Where MongoDB Panache registered a session for the running
  transaction the record joins it and commits with the aggregate; without one it is written immediately and removed
  again when the transaction does not commit, the same best-effort compensation the MongoDB outbox does.
- The STORE settings are the outbox' ones and the retention is not: `vanillabp.outbox.create-schema` decides whether
  VanillaBP creates table respectively index itself, `vanillabp.outbox.jdbc.enabled` / `.mongo.enabled` switch the
  defaults off, `vanillabp.outbox.mongo.delivery-collection` names the MongoDB collection, and
  `vanillabp.delivery.retention` decides how long a record is kept after the BPMS last asked about it. That last
  one is a property of its own because it decides correctness rather than how long support can read
  along: a delivery arriving later than the retention finds no record and runs your handler a second time, while on
  the outbox side the deduplication window ends with the dispatch and the retention only keeps a dispatched entry
  readable. Where you do not set it, it follows `vanillabp.outbox.retention`, which is where the number lived before
  the two were told apart, and VanillaBP says at startup which of the two applies. It is read globally and not per
  workflow module: one cleanup per store deletes by age across the whole table. A task your application leaves open
  is asked about until somebody completes it, so its record stays while the retention deletes the records of the
  tasks which are done.
- Any other persistence is served by a bean of your own implementing
  `io.vanillabp.integration.spi.TaskDeliveryLog`, assigned to aggregates via
  `io.vanillabp.integration.spi.TaskDeliveryLogAware<MyAggregate>`. With both defaults active the store is attributed
  by the aggregate's persistence, exactly as the outbox is, so that assignment is only needed where you brought the
  persistence yourself or want a store of your own. Without any store the startup says that deliveries are not
  deduplicated and names the way out. Such a store decides for itself how long a record lives; where the record of an
  open task has to survive the same way, implement `stillOpen`, which VanillaBP calls with the key of every
  redelivery it answers.
- `vanillabp.delivery.release-on-workflow-end` (default `false`, overridable per workflow module as
  `vanillabp.workflow-modules.<id>.delivery.release-on-workflow-end`) lets a workflow which ended delete its own
  records instead of waiting for the retention, see
  [Workflow tasks](Workflow-tasks#how-long-a-delivery-is-remembered). Both stores above implement the deletion; a
  store of your own which does not is named at startup together with the property.

## Creating the tables with Liquibase or Flyway

An application whose schema is a reviewed artifact applied by its deployment pipeline switches
VanillaBP's table creation off and applies the statements itself:

```yaml
vanillabp:
  outbox:
    create-schema: false
```

With that switch off, VanillaBP checks at startup that the tables of your relational database exist
and **ends the boot** [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#16-the-two-tables-vanillabp-owns-come-from-one-schema-artifact) when
one is missing, naming the table, the property and the artifact to apply - instead of failing at the
first workflow start, hours after the deployment.

The statements come from the artifact `io.vanillabp:vanillabp-schema`, which contains nothing but
schema definitions, so a repository holding your migrations can depend on it without pulling the
runtime:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>vanillabp-schema</artifactId>
</dependency>
```

**With Liquibase**, include the changelog from the classpath in your own:

```xml
<include file="vanillabp/schema/changelog.xml" />
```

A table name you configured is a changelog property, so a renamed table needs no fork of the
changelog: set `vanillabp.outbox.table`, `vanillabp.delivery.table`, `vanillabp.payload.table`
respectively `vanillabp.housekeeping.table` as a changelog parameter. Write the same name on both
sides, or the runtime looks for a table the changelog did not build. The runtime keys are
`vanillabp.outbox.jdbc.table`, `vanillabp.outbox.jdbc.payload-table`,
`vanillabp.outbox.jdbc.delivery-table` and `vanillabp.outbox.jdbc.housekeeping-table`.

The generated Flyway files cannot follow a name of yours. They are generated while
`io.vanillabp:vanillabp-schema` is built, and nobody knows your names then, so they carry the
defaults. Rename a table and you apply the changelog with Liquibase, or you edit the generated
statements before you apply them.

The changelog carries the indexes as well, and they are not decoration. The poller asks its store on
every wake-up when the earliest entry it owes something to is due, and without an index that question
reads the whole table: measured on PostgreSQL 16 with 200000 rows, 11 to 18 ms against 0.05 ms, and
the first number grows with the table while the second does not. The outbox table gets three of them.
Each one filters the same status and then reads a moment of its own: when the next entry is due, what
the retention may delete, and how long the oldest waiting entry has already waited. The last of them
is what the gauge `vanillabp.outbox.oldest.pending.age` is answered from, measured on PostgreSQL
16.15 in September 2026 at 0.17 ms with a backlog of 1000 entries, 28 ms with 100000 and 78 ms with
500000, against 0.07 ms at every size once the index is there. The table holding the payloads carries
one of its own, over the moment a payload was written, and the delivery table gets one for what its
retention deletes by plus the ones its reads need. An application which applied an earlier version of the
changelog picks them up from the changeset of the version which added them. An application whose
tables VanillaBP created is told at startup which index is missing and which statement adds it,
because creating an index on a large table is a decision with a lock on it rather than something a
boot should do behind your back.

**With Flyway** the advice which holds on Spring Boot - one instance and one history table per owner
of schema - does not survive this platform, so read this before copying it:

- the extension applies ONE configuration per datasource. A named configuration without a datasource
  of the same name is skipped without a word, even when it carries a `jdbc-url` of its own.
- a migration run of your own comes too late. Hibernate builds its session factory, and with
  `quarkus.hibernate-orm.schema-management.strategy: validate` compares it against the schema, before
  any `StartupEvent` observer runs.

A history per owner therefore costs either a datasource per history, whose pool exists for a single
migration and is never used again, or the startup validation. What works instead is one timeline for
everybody, with the version ranges kept apart:

```yaml
quarkus:
  flyway:
    locations: classpath:vanillabp/schema/flyway/h2,classpath:loan-approval/db/migration,classpath:db/migration
    migrate-at-start: true
```

VanillaBP numbers its own migrations in its version range (`V2.0.0` today), so leave that range
alone and an application and its workflow modules can number theirs freely. Flyway has no notion of
who wrote a migration, but a collision is loud rather than silent: the boot ends with `Found more
than one migration with version X`.

Which databases: **H2 and PostgreSQL are covered by tests**. MySQL, MariaDB, SQL Server, Oracle and
DB2 ship as well, generated by Liquibase from the same changelog, but nothing here runs them - the
same list the Camunda 7 engine serves, so VanillaBP is never the narrower of the two.

On Quarkus all four tables VanillaBP writes into are ours, so the artifact covers everything except the
Camunda 7 engine tables - those ship with the engine, as a Liquibase changelog
(`org/camunda/bpm/engine/db/liquibase/camunda-changelog.xml`) and as plain create scripts.

Both shapes are built and tested in the blueprints
[persistence-liquibase](https://github.com/vanillabp/blueprints) and `persistence-flyway`, each with
a Quarkus variant which carries the reasons above in its configuration.

### The same switch on MongoDB names indexes, not tables

`vanillabp.outbox.create-schema` reaches the MongoDB stores as well, and it means something else
there. MongoDB creates a collection with its first document, so there is no collection to create and
none to check either. What VanillaBP would have created are the indexes its questions are answered
from, and with the switch off they are yours:

```javascript
db.getCollection("vanillabp-phase-two-outbox").createIndex({ "dedupKey": 1 }, { "unique": true });
db.getCollection("vanillabp-phase-two-outbox").createIndex({ "status": 1, "nextAttemptAt": 1 });
db.getCollection("vanillabp-phase-two-outbox").createIndex({ "status": 1, "doneAt": 1 });
db.getCollection("vanillabp-phase-two-outbox").createIndex({ "status": 1, "createdAt": 1 });
db.getCollection("vanillabp-phase-two-outbox").createIndex({ "args.payloadReference": 1 }, { "sparse": true });
db.getCollection("vanillabp-phase-two-outbox-payloads").createIndex({ "createdAt": 1 });
db.getCollection("vanillabp-task-deliveries").createIndex({ "lastSeenAt": 1 });
db.getCollection("vanillabp-task-deliveries").createIndex({ "taskId": 1 });
db.getCollection("vanillabp-task-deliveries").createIndex({ "aggregateId": 1 });
db.getCollection("vanillabp-task-deliveries").createIndex({ "workflowId": 1 });
```

The names are the default ones. Where you gave a collection a name of your own with
`vanillabp.outbox.mongo.collection`, `vanillabp.outbox.mongo.payload-collection` or
`vanillabp.outbox.mongo.delivery-collection`, use that name instead.

You do not have to copy this list to find out what is missing. The startup reads what each of the
three collections carries and warns about every index which is not there, with the statement above
and a word on what it is read by. That stays a warning. The application boots, and until the index
is there the question reads the whole collection, which costs more the longer the application has
been running. The unique index over `dedupKey` is the one to act on first. It is not about speed:
without it two nodes writing the same operation at the same moment both plan it, and the BPMS is
called twice.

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
  This default exists for applications upgrading from VanillaBP 1, where there was one adapter and its ID was its type. It is not a recommendation: an ID which says WHICH system it is (`camunda8-saas` next to `camunda8-onprem`, `camunda7-loans` next to `camunda7-claims`) is what an operator reads in a log line, in a metric tag and in a process definition id, and a migration from one Camunda 8 configuration to another needs two names anyway, because both cannot be called `camunda8`. **An adapter ID must never be renamed while workflows are running:** VanillaBP persists it to know what belongs to which BPMS. See [naming adapter ids, and never renaming them](BPMS-migration#naming-adapter-ids-and-never-renaming-them).
- **A single configured adapter is the prioritized adapter.** `vanillabp.prioritized-adapters` may be omitted as long as exactly one adapter is configured.
- **`vanillabp.retired-adapters`** names the adapter ids this application USED to have. VanillaBP asks its stores at startup which ids they still hold waiting outbox entries or records of open tasks for, and names one which is not configured any more: it was renamed, which loses workflows, or removed too early. Naming it here says the leftovers are known, see [naming adapter ids, and never renaming them](BPMS-migration#naming-adapter-ids-and-never-renaming-them).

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

The order in which adapters are used is defined by `vanillabp.prioritized-adapters`, and which adapter is asked first can be said again for a workflow module and for a single workflow: [the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at). New workflows always start in the first adapter of the list which counts for them, existing workflows are located by asking the adapters in priority order (cached after the first successful election). That is what enables [BPMS migration](BPMS-migration) scenarios without touching business code.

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
per-adapter namespace. A key which varies by scope may be written again for a workflow
module, for a workflow and for a single task:
[the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at).

`deployment-failure: warn` only takes effect for adapters which are *not* first in the priority list, neither for the workflow module nor for any of its workflows. A failing deployment of an adapter being first priority anywhere always aborts booting, since new workflows could not be started otherwise.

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
- In dev mode a change to a BPMN file triggers a hot reload, and so does a new BPMN file
  you add while the application runs.
- Workflow processing starts before the application serves traffic (Quarkus'
  `StartupEvent`), whereas Spring Boot starts it once the application is fully ready
  (`ApplicationReadyEvent`). On graceful shutdown both platforms stop workflow
  processing of extensions and adapters in reverse start order.

### Overriding configuration via environment variables

All `vanillabp.*` properties can be overridden by environment variables (e.g. `VANILLABP_ADAPTERS_CAMUNDA8_DEPLOYMENT_FAILURE=warn`). One limitation applies on all platforms: an environment variable can only **override** an adapter or workflow module already declared in a configuration file. It cannot **introduce** a new entry whose ID contains dashes or dots, because the binder cannot reconstruct the ID from the variable's name (`C8_CLOUD` could mean `c8-cloud`, `c8.cloud` or a nested key). Instead of silently ignoring such a variable, VanillaBP fails the startup with a message naming the variable, the configured IDs and the fix: declare the ID in a configuration file (e.g. `vanillabp.adapters.<id>.type`) and use environment variables to override its values.

A key with a dash in it needs a second look, because the name of a variable is not the name of the property. Quarkus turns everything which is neither a letter nor a digit into an underscore and writes the name in capitals, so `vanillabp.adapters.camunda8.rest-address` is `VANILLABP_ADAPTERS_CAMUNDA8_REST_ADDRESS` and the spelling without the dash, `VANILLABP_ADAPTERS_CAMUNDA8_RESTADDRESS`, reaches nothing. One rule covers every key, wherever the dash sits.

Spring Boot reads the other spelling: there the form which is always read drops the dash (see [the same section on the Spring Boot page](Spring-Boot-integration#overriding-configuration-via-environment-variables)). An application deployed on both platforms, or a pipeline running one example against both, therefore sets two variables for one property. Nothing reports the wrong one: a variable no property matches is not read, and the setting keeps what the configuration file gave it.

## Building a native image

The extension builds as a native image. There is nothing to configure for it:

```shell
mvn package -Dquarkus.native.enabled=true -Dquarkus.native.container-build=true
```

The BPMN files of your workflow modules and the configuration files they ship are put into the
image on your behalf, so a binary reads a module's settings and its profile-specific variants
exactly as the JVM does. What a profile still decides once the image exists, which file a
binary does not read, and what your BPMS adapter adds to all of this:
[running a VanillaBP application as a native image](Native-images).
