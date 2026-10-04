VanillaBP runs an application against more than one BPMS at a time. That is what
makes moving from one BPMS to another possible without touching business code: from
an on-premises cluster to SaaS, from an old engine version to a new one, or from one
vendor to another.

1. [How it works](#how-it-works)<br>
   The configuration which is the whole feature, and what happens to new and to existing workflows.
1. [Election guarantees](#election-guarantees)<br>
   What VanillaBP promises about which BPMS an operation reaches.
1. [Adapters which can only guess](#adapters-which-can-only-guess)<br>
   The one property of a BPMS a migration stands or falls on.
1. [The election cache](#the-election-cache)<br>
   What is remembered about a successful election, and why losing it costs nothing but time.
1. [When a workflow ends](#when-a-workflow-ends)<br>
   What happens to a cached election once its workflow is over.
1. [Watching the cache](#watching-the-cache)<br>
   The meters the cache publishes, and what a rising number means.
1. [Naming adapter ids, and never renaming them](#naming-adapter-ids-and-never-renaming-them)<br>
   Why an id is persisted state, and what to do instead of renaming one.
1. [Consistency of workflow starts (remote BPMS)](#consistency-of-workflow-starts-remote-bpms)<br>
   What the two-phase start guarantees while several BPMS are configured.
1. [Leaving tenants behind](#leaving-tenants-behind)<br>
   Changing the name-clash-avoidance mode as a migration rather than as a setting.

### How it works

Configure every BPMS as an *adapter instance* and order them by priority:

```yaml
vanillabp:
  prioritized-adapters:
    - new-bpms          # first priority: new workflows start here
    - old-bpms          # existing workflows are still found here
  adapters:
    new-bpms:
      type: camunda8    # see 'Available BPMS adapters' for the types available
      # ... connection settings of the new cluster
    old-bpms:
      type: camunda7
```

The `type` selects one of the [available BPMS adapters](BPMS-adapters); its connection
settings are documented in the adapter's own wiki.
The same BPMS type may be configured under several ids (e.g. two clusters of the same product).
The priority list can be said again per workflow module and per workflow
(`vanillabp.workflow-modules.<module>.prioritized-adapters` /
`...workflows.<bpmn-process-id>.prioritized-adapters`), and which of them counts is
[the levels a setting is written at](Workflow-modules#the-levels-a-setting-is-written-at).

Two rules route every operation:

1. **New workflows always start in the first-priority adapter.** No probing happens
   on start.
2. **Operations on existing workflows go to the BPMS holding the workflow.**
   Completing or canceling an asynchronous task, completing a user task and
   correlating a message all *elect* the adapter by asking each one, in priority
   order: "do you know this workflow/task?" The first adapter answering "yes"
   executes the operation.

So a migration is just a configuration change: promote the new BPMS to first
priority and keep the old one in the list. New workflows start in the new BPMS
while existing workflows continue to completion in the old one. Once the old BPMS
runs no more workflows, remove it from the configuration.

BPMN models are deployed to **all** configured adapters of a workflow module (the
union of module-level and workflow-level priority lists), so every listed BPMS is
ready to serve its workflows.

### Election guarantees

- An adapter answers only for the workflow it is asked about, and the question carries
  the workflow module and its BPMN processes, not just the aggregate id. That matters
  twice: aggregate ids are unique per aggregate type and not across your application, so
  two workflow modules can both hold an id `1`; and two adapters may share one backend,
  which is what a migration between two scopings of one BPMS looks like, where a task id
  is addressable from either side. Each adapter translates the question into what its
  BPMS knows the processes by (a tenant, prefixed identifiers, a table prefix) and
  answers "unknown" for everything else. VanillaBP's adapters do that; an adapter of your
  own has to (`MigratableProcessService`, section "The election contract").
- The same holds for what an operation WRITES, not only for what a probe answers. A
  changed aggregate pushed into a workflow is the example: on an embedded engine that
  write is what makes conditional events re-evaluate, so writing it into a workflow of
  another module or of another adapter id would advance a workflow nobody asked about.
  You do not have to do anything for this; it is named here because a reader checking
  whether their setup is safe should not have to know which of the two paths a version
  fixed.
- An adapter answering "the workflow is unknown to me" lets the next adapter of the
  list answer.
- An unreachable adapter stops the operation: VanillaBP retries the probe briefly
  and then fails the business operation. It never falls back to the next adapter,
  because the unreachable BPMS might be the one holding the workflow, and executing
  the operation elsewhere would be wrong. Retry the business operation once the
  BPMS is reachable again.
- A workflow reported as already completed makes the operation a no-op (logged as
  a warning).
- If **no** adapter knows the subject, a guiding exception explains the likely
  causes (`TaskNotFoundException` / `WorkflowNotFoundException`). [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#4-an-adapter-answers-the-election-only-for-its-own-scope)
- Where VanillaBP knows what the BPMS calls the workflow, it passes that id along with
  the question on the paths which have to wait for an answer. It is a shortcut and never
  the answer: an adapter may use it to say "yes" earlier than its read model can, and it
  may never read "the engine does not know this key" as "the workflow is unknown to me",
  because an engine forgets a workflow the moment it ends and only "unknown" sends the
  next operation to another BPMS. Nothing new is asked of any BPMS for the id: it comes
  out of the record VanillaBP wrote when a task of that workflow was delivered, and out
  of the election cache.

### Adapters which can only guess

An adapter answers the election from what its BPMS can be asked, and two configurations cannot ask,
so then the answer is an optimistic yes:

- **The Process-Engine-API adapter**, always: that API delivers tasks and answers no question about a
  running instance.
- **A Camunda 8 adapter which booted DEGRADED.** That adapter
  [requires a cluster it can search](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Deviations#the-cluster-has-to-be-one-the-adapter-can-search),
  and normally a cluster which refuses ends the boot. What survives it is an adapter which is not the
  module's first-priority adapter and carries `deployment-failure: warn` - it deployed nothing, so it
  cannot locate a workflow either. That is exactly the migration AWAY from such a cluster, which is
  why this case exists at all.

Such an adapter wins every election it takes part in, because the walk stops at the first `ACTIVE`.
With one BPMS configured that costs nothing, and it is why the configuration is allowed at all: the
only candidate is the right one. In a migration it decides everything. Two adapters in
`prioritized-adapters`, the first of them a guessing one, means every operation goes to that first one,
whatever BPMS really holds the workflow, and the second one is never asked. The setup then routes by
list order rather than by knowledge, and nothing but the missing progress shows it.

**VanillaBP does not let you start such an application.** An adapter says whether it can ask its BPMS
at all, and where a workflow module prioritizes a guessing adapter next to another one, the boot ends
with a message naming the adapter, the module and the ways out. The check runs once the adapters
deployed, because an adapter only knows then what its BPMS can do, and before anything touches a
workflow.
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#4-an-adapter-answers-the-election-only-for-its-own-scope)

What to do about it, in this order: give that BPMS what it needs to answer exactly, which on
Camunda 8 means a cluster the adapter can search; or, where the guessing adapter is the OLD BPMS of
the migration and no workflow of it is left, remove it from the list. A migration whose new BPMS can
only guess is one to postpone. A migration off a Camunda 8 cluster which cannot be searched is the
one case where accepting the routing below is the answer rather than a shortcut: the old adapter
cannot be given what it needs, which is why you are migrating away from it.

Where you want that routing anyway - a test setup, a migration you are steering by hand - say so and
the message becomes a warning instead of the end of the boot:

```yaml
vanillabp:
  election:
    guessing-adapters: ACCEPTED     # or per module:
  workflow-modules:
    my-module:
      election:
        guessing-adapters: ACCEPTED
```

### The election cache

Successful elections are cached (workflow module, BPMN process, aggregate ID →
adapter ID), so repeated operations on the same workflow skip the probing walk and
ask the right BPMS directly. The default cache lives in one application instance, and
what that means for several of them is collected under
[running more than one node](Running-more-than-one-node). Cache entries are hints, not truth: if a cached
adapter no longer knows the workflow, VanillaBP falls back to the full probing walk
and repairs the entry. A stale entry costs one extra probe, never correctness. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#5-what-the-election-remembered-is-a-hint-never-an-answer)

Elections are not the only thing that fills the cache: VanillaBP also records what it
knows without asking anybody, namely after it started a workflow in a BPMS and whenever
a BPMS delivers something of that workflow (a task, a user task, a start the BPMS
performed itself). The end of a workflow is recorded too, and differently: see
[When a workflow ends](#when-a-workflow-ends).

That record is what lets an operation shortly after a start succeed on a BPMS which
answers from an eventually consistent read model. Such a BPMS honestly reports a workflow
it created moments ago as unknown, and VanillaBP knows better: it started that workflow
there. So it plans the operation and returns, and the dispatch which runs after your
commit asks again, for as long as that BPMS says it may need (Camunda 8:
[`workflow-visibility-timeout`](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#timeouts-and-worker-settings),
10 seconds by default). A workflow nobody recorded is not waited for: a wrong ID raises
`WorkflowNotFoundException` in your call, as it should.

**Nothing waits inside your transaction.** The election runs where you called
`correlateMessage`, `completeTask` or `aggregateChanged`, so it asks each BPMS once and
gets out of the way: your transaction commits, its database connection goes back to the
pool and the rows it wrote are unlocked. The waiting - for an unreachable BPMS, and for a
read model which has not caught up - happens where the entry is dispatched, and there it
costs the entry time on the store rather than your application a connection.
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#27-phase-one-asks-once-and-the-waiting-happens-where-no-transaction-is-open)

Reading is the exception, and for the same reason: `getWorkflowHistory` and
`getProcessDefinitions` have nothing to plan and nobody repeats them later, so they do
the waiting themselves, bounded by the same record and the same window.

What you see per case: a BPMS which reports itself unreachable fails your call at once,
naming the adapter. A task the BPMS does not know fails at once as well - that answer is
exact, and asking again would change nothing. A workflow your application started which
the BPMS has not made searchable yet costs nobody's time: the operation is planned, your
caller commits, and nothing waits for the cluster. The entry is then due again after the
window the adapter names for its read model - on Camunda 8 the ten seconds of
`workflow-visibility-timeout` - so lower that value where your cluster catches up faster and
you want the operation sooner. Waiting like this uses none of the attempts of
`vanillabp.outbox.block-after-attempts`. If the exporter of the cluster stops instead, the
entry is repeated until `vanillabp.outbox.wait-for-visibility-at-most` passed since it was
written, about four hours by default, and only then blocked. Where the work hangs on a job the
cluster raises its own incident.

The record in the cache is not the only thing which says that your application started a
workflow. Once the BPMS created it, VanillaBP also writes a row about that start into the
[log of processed deliveries](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again),
in your database. Correlating a message and `aggregateChanged` read that row where the cache
has no record, so they stay patient after a restart, on another node and after the cache
forgot. Before, such an operation failed with `WorkflowNotFoundException` while the read model
was behind, and one already planned was dropped as stale when it was dispatched.

The default cache is in-memory, bounded and expiring. Nothing has to be configured;
if your application keeps more workflows hot than the cache holds, raise its bounds:

| Property | Default | Meaning |
|---|---|---|
| `vanillabp.workflow-adapter-cache.max-entries` | 10&nbsp;000 | how many records are kept, the least recently used one is dropped beyond that |
| `vanillabp.workflow-adapter-cache.time-to-live` | `PT1H` | how long a record is kept |
| `vanillabp.workflow-adapter-cache.ended-time-to-live` | `PT5M` | how long the record of a workflow which ended is kept |
| `vanillabp.workflow-adapter-cache.release-on-workflow-end` | `false` | whether the BPMS reports the end of a workflow so its record can go early |

A record costs roughly 300 bytes, so the default cache fills about 3&nbsp;MB and
100&nbsp;000 records about 30&nbsp;MB. The bound is hard on purpose: a lost record
costs one extra round of asking the BPMS, never a wrong answer.

**Without a shared cache, several nodes leave a residual.** The record which makes VanillaBP wait for
an eventually consistent BPMS is held by the node which started the workflow or received a delivery of
it. An operation reaching any other node has no such record, so it does not wait, and it fails with a
`WorkflowNotFoundException` while the BPMS is still catching up. Retrying the business operation works,
because by then the workflow is searchable. Sharing the cache removes the case.

Applications running as a cluster let all instances share elections through a single bean
implementing `io.vanillabp.integration.spi.WorkflowAdapterCache`. That bean replaces the
default automatically: on Spring Boot by bean overriding, on Quarkus because the default
is a `@DefaultBean`.

For Hazelcast the bean is shipped and needs no code at all, only the dependency
`io.vanillabp:hazelcast-shared-election-cache-spring-boot` respectively
`...-quarkus` and the settings which say where the other nodes are
([hazelcast-shared-election-cache](https://github.com/vanillabp/hazelcast-shared-election-cache)).
The nodes of your application form the cluster themselves, and in Kubernetes they find
each other through a headless service, without multicast and without any address being
configured.

On any other infrastructure you write the bean yourself, which is three methods (`get`,
`put`, `invalidate`) plus `putEnded` where you want the shorter lifetime of the next
section. Redis, a table of your own, whatever the application already runs: this
interface is the contract, and a cache written against it is not the lesser way.

**A shared cache is also the answer when the probing itself gets expensive.** VanillaBP asks
the BPMS which adapter holds a workflow rather than keeping a register of its own, and with
an in-memory cache every node pays that question once per workflow. Shared, the node which
started the workflow writes the association and every other node reads it, so the BPMS is
asked once per workflow rather than once per workflow and node. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#25-a-workflow-is-located-by-asking-not-by-a-registry) Nothing else has to change,
and the entries stay hints: a node reading one still probes the adapter it names, so a wrong
or stale entry costs a walk and never a wrong route.

**A call which names a task needs neither.** `completeTask`, `cancelTask` and an
`aggregateChanged` naming the task whose scope receives the values are answered from the delivery
record of that task, which lives in the database of the workflow aggregate and is therefore read by
every node without a cache and without a question to any BPMS, see
[The record also says which BPMS holds the task](Workflow-tasks#the-record-also-says-which-bpms-holds-the-task).
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#30-a-task-operation-is-routed-by-the-record-the-delivery-of-that-task-wrote)
The recommendation above stands for everything else - correlating a message, a workflow-wide push,
reading the viewer API - and it stays the answer wherever no record exists.

### When a workflow ends

A workflow which ended has a record in the cache, and that record can never be useful
again. It is not deleted, though, because "the workflow is over" does not mean "nothing
else arrives": a `completeTask` which lost its race with a timeout, a message correlated
by an endpoint which did not learn about the end, an outbox entry dispatched behind it and
a read of the viewer API all still show up. With the record each of them asks the BPMS
which held the workflow, hears that it is completed and becomes the warned no-op described
above. Without the record the full walk runs, and once the BPMS has forgotten the instance
that no-op turns into a `WorkflowNotFoundException` (Camunda 7 forgets after its
`history-time-to-live`, Camunda 8 when the secondary storage drops the finished process).

So the record is MARKED rather than deleted. It still answers, and it is kept for
`ended-time-to-live` (five minutes) instead of `time-to-live` (one hour). That is what
makes the difference in a shared cache: a cluster of a dozen nodes running thousands of
workflows a day pays for the records of workflows which are long over, and this is what
takes them out.

For VanillaBP to know that a workflow ended, the BPMS has to say so, and it says so only
where somebody asked. Three things ask: a `@WorkflowEnded` method of your application,
`vanillabp.delivery.release-on-workflow-end`, and
`vanillabp.workflow-adapter-cache.release-on-workflow-end`. Each of them attaches a
listener respectively a worker to every deployed process of the workflow module, and one
of them is as expensive as three, so the cache costs nothing extra where you already use
one of the others. That is why the switch defaults to `false`: an application which never
asked about the end of its workflows should not start paying for it because of a cache.

It stays best effort. The Process-Engine-API does not report the end of a workflow at all,
and Camunda 8 reports a completed workflow but never a terminated one. Where no
notification arrives, the record lives its ordinary time-to-live, which is what it did
before.

Your own cache bean decides for itself. `putEnded` is a default method falling back to
`put`, so a bean written against the three methods it had before keeps working unchanged,
and its records of ended workflows live as long as any other. Implement the method to give them a life of
their own, the way your infrastructure expresses it (Redis: an `EX` of its own; Hazelcast:
a per-entry `ttl`).

### Watching the cache

If your application uses [Micrometer](https://micrometer.io) (on Spring Boot the
Actuator exposes whatever Micrometer knows, on Quarkus the Micrometer extension does),
VanillaBP reports these meters:

These three say what the election asked, and they are reported whichever cache you use -
the default, the one VanillaBP ships for Hazelcast, or one you wrote yourself:

| Meter | Meaning |
|---|---|
| `vanillabp.workflow.adapter.cache.hits` | operations answered from the cache |
| `vanillabp.workflow.adapter.cache.misses` | operations which had to ask the BPMS |
| `vanillabp.workflow.adapter.cache.ended.marks` | records of workflows which ended, since the application started |

These five are the default cache's own, because only it can know them. They carry the name
of that implementation, and a different cache publishes what IT knows under a prefix of its
own instead:

| Meter | Meaning |
|---|---|
| `vanillabp.inmemory.election.cache.size` | records currently held |
| `vanillabp.inmemory.election.cache.size.ended` | how many of the records held belong to ended workflows |
| `vanillabp.inmemory.election.cache.evictions` | records dropped because the cache was full |
| `vanillabp.inmemory.election.cache.evictions.unused` | records dropped before they were ever used |
| `vanillabp.inmemory.election.cache.lost.hints` | operations which would have been a hit with a bigger cache |

Without Micrometer nothing of this is published and your application runs as before. And
with a shared cache in use the second table is simply absent rather than reporting zeros:
a meter which cannot mean anything is worse than one which is missing, since a dashboard
shows it as a cache which is broken.

Whether the release works is `size.ended`: it rises while workflows end and falls again as
the shorter lifetime takes those records away. A number which stays at zero while workflows
are ending means the end is not reported to VanillaBP, so the switch of the previous
section is the place to look. With a cache which does not report its size, `ended.marks` of
the first table answers the same question.

Whether the cache is too small shows in the last row, not in a full cache: a full
cache is normal, and a record of a workflow nobody ever asks about again is no loss.
Once ten records were dropped for lack of space and looked up afterwards within an
hour, VanillaBP logs a warning naming the number and the property to raise. A healthy
application never sees it.

### Naming adapter ids, and never renaming them

An adapter id is the name of one BPMS instance in your configuration, and it is worth choosing
deliberately. That an id without a `type` is taken FOR the type is a convenience for applications
upgrading from VanillaBP 1, where there was one adapter and its id was its type. It is not a
recommendation:

- **an id says which system it is, not which product.** `camunda7-frankfurt` and `camunda7-vienna`
  if two engines run in two datacenters, `camunda7-loans` and `camunda7-claims` if they differ by
  the database they own, `camunda8-saas` next to `camunda8-onprem`, `camunda8-8-7` next to
  `camunda8-8-9` while a cluster version is being left behind. An operator reading a log line, a
  metric tag or a viewer's process definition id sees the id, not your configuration;
- **a migration needs two names anyway.** Moving from one Camunda 8 configuration to another one -
  another cluster, another scoping, another cluster version - means both configurations run side by
  side for as long as the old workflows take, and they cannot both be called `camunda8`. Choosing
  the speaking name up front saves the one rename you must not do, see below;
- **only the type has to be named** where the id is not the type: `type: camunda8` in the section.
  Nothing else changes.

> [!CAUTION]
> **An adapter id must never be renamed while workflows are running.** VanillaBP uses it to
> identify what belongs to which BPMS, and it persists it. Renaming an id is not a rename: it is a
> new adapter which never processed anything, next to an old one nothing serves any more.

What the id is persisted in, and what a rename costs:

| Where | What a rename does |
|---|---|
| the phase-two outbox, for every open START entry | the entry names the adapter elected in phase one. Under the new name nothing serves it, so the dispatch fails with a guiding message and the entry is finally blocked - the workflow was persisted and never started |
| the delivery log of every task processed so far | the delivery key is built from the delivering adapter, the workflow module, the BPMN process, the event and the delivery id. Under a new name every key changes, so a redelivery no longer finds its record: the `@WorkflowTask` method runs a second time, and the age of an open task starts over |
| the election cache | entries become useless hints. Harmless: the election falls back to the walk and repairs them |
| process definition ids handed to the application | the viewer's ids are namespaced with the adapter id (`<adapter-id>#<native-id>`), so an id a UI still holds is answered with `ProcessDefinitionNotFoundException` until it asks again |

The way to change a BPMS is therefore always the same, and it is the recipe this page is about: add
the new adapter id, put it first in `prioritized-adapters`, let the old workflows finish in the old
id, and remove the old id once nothing runs there any more. Removing an id whose workflows have
ended costs nothing; renaming one costs the workflows. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#17-an-adapter-id-is-an-identity-and-is-never-renamed-while-anything-is-still-open)

**VanillaBP notices the leftovers at startup.** It asks its own stores, once per BPMN process while
the application boots, which adapter ids they still hold something for: the outbox entries which are
waiting, and the records of tasks which are still open. An id which is not configured any more gets
a WARN naming both readings, because both cost something and only the application knows which one it
is:

```
The adapter id 'camunda8-old' is NOT configured any more, but it still has waiting phase-two outbox
entries of BPMN process 'LoanApproval' (workflow module 'loan-approval'). [...] the id was RENAMED -
then the workflow was persisted and never started - or it was removed while its BPMS still had work
left. To solve this either
  - configure 'vanillabp.adapters.camunda8-old.*' again [...], or
  - state that you know about the leftovers: vanillabp.retired-adapters: [camunda8-old]
```

It warns rather than failing the boot: the entries are not lost, they wait, and an application which
is being repaired must not be stopped from starting. Where the last step of a migration is done and
the leftovers are known, say so once:

```yaml
vanillabp:
  retired-adapters:
    - camunda8-old      # its workflows ended; whatever is left in the stores is known
```
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#47-a-store-which-cannot-name-its-waiting-adapter-ids-at-a-start-names-them-at-the-first-dispatch)

One limit is left in every setup. An entry which used up `vanillabp.outbox.block-after-attempts` is
blocked and no longer part of the question, because it waits for a person rather than for a dispatch;
it has an ERROR of its own naming the workflow it lost. And a rename while nothing is waiting and no
record is left is not detectable at all - there is nothing to compare against, and nothing breaks
either, except process definition ids an application already holds.

### Consistency of workflow starts (remote BPMS)

Starting workflows in a remote BPMS uses a transaction outbox: the start is
persisted with your local transaction and executed against the BPMS after the
commit. A crash in between is recovered by re-dispatching the entry, which gives
**at-least-once** semantics: in rare crash scenarios the same start may reach the
BPMS twice. VanillaBP minimizes duplicates on several layers (a unique outbox entry
per workflow, retention of dispatched entries, and a probe before every RE-dispatch
that checks whether the workflow meanwhile exists), but a small residual window
remains as an eventual-consistency property. See [your adapter's wiki](BPMS-adapters)
for the BPMS-specific details.

### Leaving tenants behind

The same mechanism migrates a setup between two [name-clash-avoidance modes](Workflow-modules#how-name-clashes-are-avoided).
The practical reason: BPMS vendors license per tenant, so leaving tenants behind for prefixed identifiers may save
money. It cannot be a simple property change, because the identifiers the BPMS knows would change and workflows
started earlier would no longer be found. So migrate instead:

```yaml
vanillabp:
  prioritized-adapters:
    - camunda8-prefixed      # new workflows start here
    - camunda8-tenants       # workflows started earlier still live here
  adapters:
    camunda8-prefixed:
      type: camunda8
      rest-address: http://localhost:8080      # the SAME cluster
      name-clash-avoidance: use-prefix
    camunda8-tenants:
      type: camunda8
      rest-address: http://localhost:8080
      name-clash-avoidance: by-adapter
```

Both schemes coexist on one cluster, which is exactly what the prefix buys: a prefixed deployment cannot clash
with a tenant-based one. New workflows start in the first-priority adapter, operations on existing workflows are
routed to the adapter holding them, and once no workflow of the old scheme is left you remove the old adapter id
(the old tenant can then be deleted in the BPMS).

**Two adapter ids of one BPMS type ask something of that BPMS**, and it differs per BPMS: one may need a way to tell
which of the two a key belongs to, another may need separate storage for its two engines, and a third may refuse the
setup. Whatever it is, the boot says so with a message naming both ids rather than letting the two ids write over
each other. Before you plan such a migration, read what your BPMS asks for:
[Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#two-adapter-ids-on-one-cluster),
[Camunda 7](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration#several-engines-side-by-side).
A single adapter id of a type needs none of it.
