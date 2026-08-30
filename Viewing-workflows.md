Business applications often want to *show* a workflow: the BPMN diagram of the process and, coloured on top of it,
what already happened in that concrete workflow. VanillaBP provides everything a BPMN viewer such as
[bpmn.io](https://bpmn.io/) needs, from every BPMS, through the same three methods of `ProcessService`:

```java
List<ProcessDefinition> getProcessDefinitions(A workflowAggregate, String historyContext);
InputStream            getBpmnXml(String processDefinitionId);
WorkflowHistory        getWorkflowHistory(A workflowAggregate, String historyContext);
```

The methods only read: nothing is persisted, no transaction is required and the workflow is not advanced. The record
types `ProcessDefinition`, `WorkflowHistory` and `WorkflowElementHistory` are documented in the
[SPI's README](https://github.com/vanillabp/spi-for-java#viewing-bpmn-and-execution-history-of-workflows).

1. [The three parts](#the-three-parts)<br>
   What each of the three methods returns, and in which order a viewer calls them.
1. [Digging into call activities](#digging-into-call-activities)<br>
   How a viewer descends into a called process, level by level.
1. [Process definition ids are opaque](#process-definition-ids-are-opaque)<br>
   Why the id has to travel back unchanged, and what VanillaBP put into it.
1. [Ended workflows](#ended-workflows)<br>
   How long a finished workflow can still be shown.
1. [Right after the start](#right-after-the-start)<br>
   Why a viewer opened seconds after the start still sees the workflow on an eventually consistent BPMS.
1. [Errors](#errors)<br>
   The two exceptions and what each of them means.
1. [BPMS specifics](#bpms-specifics)<br>
   Which data a BPMS can serve, and where the gaps are written down.

## The three parts

1. `getProcessDefinitions(aggregate, null)` returns the definition the workflow runs on (its `usedByElements`
   is `null`) plus the definitions its call activities would call next, each naming the call-activity elements
   using it. Simple processes without call activities therefore return exactly one entry.
1. `getBpmnXml(processDefinitionId)` returns the BPMN XML of one of those definitions: feed it to the viewer.
1. `getWorkflowHistory(aggregate, null)` returns when the workflow started, when it ended (if it did) and the
   history of its elements in execution order: element id, start and end time, whether it was canceled and an error
   message if the element is currently in error. Use the element ids to colour the diagram.

## Digging into call activities

A call activity's `WorkflowElementHistory` carries a `secondaryWorkflowHistoryContext` once it was executed. Pass
that value back as the `historyContext` argument to look at the *called* workflow: `getProcessDefinitions` then
returns the definition that instance actually runs on (plus ITS call activities), and `getWorkflowHistory` its
element history. That way a viewer lets users drill down the tree of processes level by level.

## Process definition ids are opaque

Never parse, compose or shorten a `ProcessDefinition#id()`, nor the `processDefinitionId` inside a
`WorkflowHistory`. VanillaBP namespaces the BPMS' own id with the adapter id that can resolve it, because a
workflow may run in any of the [configured BPMS](BPMS-migration) and `getBpmnXml` has no workflow aggregate to
derive the BPMS from. Pass the id back unchanged; a viewer may of course carry it in a URL.

## Ended workflows

Viewing is not limited to running workflows: as long as the BPMS still holds the workflow's data, definitions and
history are served for ended workflows too, which is what most viewers show. Once the BPMS cleaned it up (history
retention), a guiding `WorkflowNotFoundException` explains it.

## Right after the start

A BPMS which answers from an eventually consistent read model (Camunda 8 searches its query API, fed by an
exporter) reports a workflow created moments ago as unknown, although it is running. A viewer opened right after
the start is exactly that case, so a read waits: where VanillaBP knows which BPMS holds the workflow, because it
started it there or received a delivery of it, it asks that BPMS again until the workflow shows up or the BPMS'
own window has passed (Camunda 8:
[`workflow-visibility-timeout`](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#timeouts-and-worker-settings),
10 seconds by default). In normal operation that is a wait of one to three seconds, and your call returns the
history it asked for.

A workflow nobody recorded is not waited for: a wrong id fails at once, as it should. And where the window passes
without an answer, the `WorkflowNotFoundException` names the BPMS which was expected to hold the workflow, because
an exporter which has stopped looks exactly like one which is a moment behind.

## Errors

- `WorkflowNotFoundException` — no configured BPMS knows the workflow (never started, started elsewhere, its
  history was cleaned up, or an expected BPMS stayed silent for the whole window above).
- `ProcessDefinitionNotFoundException` — the given definition id is malformed, belongs to an adapter which is not
  configured (any more), or names a definition the BPMS does not hold any more.

## BPMS specifics

*Which* data a BPMS can serve differs: some record every flow node, some only activities, some no element history
at all. Remote BPMS may also lag behind (eventual consistency) or require additional infrastructure. Where an
adapter serves less than the API offers, its *Deviations* page says so:

1. *Camunda 7* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations)
1. *Camunda 8* — [Learn more...](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Deviations)
1. *bpm-crafters Process-Engine-API* — [Learn more...](https://github.com/vanillabp/process-engine-api-adapter/wiki/Deviations)
