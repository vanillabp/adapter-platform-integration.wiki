## BPMS migration

VanillaBP's headline feature: running an application against **more than one BPMS at
a time** and moving from one BPMS to another **without touching business code** —
e.g. from an on-premises cluster to SaaS, from an old engine version to a new one,
or from one vendor to another.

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
The priority list can be overridden per workflow module and per workflow
(`vanillabp.workflow-modules.<module>.prioritized-adapters` /
`...workflows.<bpmn-process-id>.prioritized-adapters`) — the most specific non-empty
list wins.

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

- An adapter answering "the workflow is unknown to me" lets the next adapter of the
  list answer.
- An adapter that is **unreachable** stops the operation: VanillaBP retries the
  probe briefly and then fails the business operation — it never "falls back" to
  the next adapter, because the unreachable BPMS might be the one holding the
  workflow (executing it elsewhere would be wrong). Retry the business operation
  once the BPMS is reachable again.
- A workflow reported as already completed makes the operation a no-op (logged as
  a warning).
- If **no** adapter knows the subject, a guiding exception explains the likely
  causes (`TaskNotFoundException` / `WorkflowNotFoundException`).

### The election cache

Successful elections are cached (workflow module, BPMN process, aggregate ID →
adapter ID), so repeated operations on the same workflow skip the probing walk and
ask the right BPMS directly. Cache entries are **hints, not truth**: if a cached
adapter no longer knows the workflow, VanillaBP falls back to the full probing walk
and repairs the entry — a stale entry costs one extra probe, never correctness.

The default cache is in-memory, bounded (10&nbsp;000 entries) and expiring (1&nbsp;hour) —
no configuration needed or offered. Applications running as a **cluster** can let
all instances share elections by defining a single bean implementing
`io.vanillabp.integration.spi.WorkflowAdapterCache` (three methods: `get`, `put`,
`invalidate`) backed by their own caching infrastructure (Redis, Hazelcast, ...).
The application-provided bean replaces the default automatically — on Spring Boot by
bean overriding, on Quarkus because the default is a `@DefaultBean`. VanillaBP
deliberately does not ship a distributed cache implementation: your cache
infrastructure is your choice.

### Consistency of workflow starts (remote BPMS)

Starting workflows in a remote BPMS uses a transaction outbox: the start is
persisted with your local transaction and executed against the BPMS after the
commit — a crash in between is recovered by re-dispatching the entry. This gives
**at-least-once** semantics: in rare crash scenarios the same start may reach the
BPMS twice. VanillaBP minimizes duplicates on several layers (a unique outbox entry
per workflow, retention of dispatched entries, and a probe before every RE-dispatch
that checks whether the workflow meanwhile exists), but a small residual window
remains as an eventual-consistency property — see [your adapter's wiki](BPMS-adapters)
for the BPMS-specific details.
