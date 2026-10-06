Nothing has to be configured to run a workflow application on several nodes. VanillaBP keeps no state in a
node: the workflow aggregate, the outbox and the log of processed deliveries live in your database, every node
reads and writes the same rows, and a node which starts is a node which can serve any workflow.

What changes with the second node is what each node KNOWS, and three consequences follow from it. Each is
explained in full on the page which owns the topic; this page is the list a team going to a cluster works
through.

1. [The election cache is per node](#the-election-cache-is-per-node)<br>
   What that costs, the one case where it is more than a cost, and when a shared cache is worth writing.
1. [A redelivery may reach another node](#a-redelivery-may-reach-another-node)<br>
   Why the delivery record makes that a non-event.
1. [A node which did not start a workflow waits differently](#a-node-which-did-not-start-a-workflow-waits-differently)<br>
   The visibility window of a remote BPMS, seen from a node which knows nothing about that workflow.
1. [A node which goes away may leave work behind](#a-node-which-goes-away-may-leave-work-behind)<br>
   Why no node wakes another, and the one number which decides how late that work goes out.
1. [What else the second node changes](#what-else-the-second-node-changes)<br>
   The retention cleanup, the one piece of work only one node does, and the metrics - none of which is a switch.

## The election cache is per node

VanillaBP finds out which BPMS holds a workflow by asking the configured adapters in priority order, and what it
learns goes into the [election cache](BPMS-migration#the-election-cache). The default cache is a map inside the
node, so a second node starts with an empty one and fills it from its own operations.

For routing that is a cost and never a risk. An entry is a hint, never an answer: an adapter which no longer
knows the workflow sends VanillaBP back to the full walk, and the entry is repaired
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#5-what-the-election-remembered-is-a-hint-never-an-answer).
So a cluster of five nodes asks the BPMS about a workflow up to five times instead of once, which against an
embedded engine is a query on your own database and against a remote BPMS one round trip. If that is all your
setup is affected by, you need no shared cache: run the nodes and let each build its own.

There is one case where the empty cache is more than a cost, and it is worth knowing before you meet it. Not
everything in the cache was learned by asking: when your application starts a workflow, the node which did it
writes down which BPMS it started that workflow in, and it knows that without asking anybody because it is the
one which did it. That note is what lets an operation succeed while an eventually consistent BPMS has not
caught up: the operation is planned and the dispatch after your commit asks again, for as long as
[the adapter's window](#a-node-which-did-not-start-a-workflow-waits-differently) allows. A node which knows
nothing about the workflow has nothing to be patient with. It asks, the BPMS answers honestly that it does not
know the workflow yet, and your call raises `WorkflowNotFoundException` rather than waiting.

For correlating a message and for `aggregateChanged`, a second note makes this rare. Once the BPMS created the
workflow, VanillaBP writes a row about that start into the
[log of processed deliveries](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again), in your
database. Every node reads that row, a restarted node too, and it says the same thing the cache would: this
BPMS started the workflow. So a node with an empty cache is as patient as the node which did the starting. What
the row cannot cover is the moment before it exists. It is written after your commit, when the outbox
dispatches the start, so a correlation which reaches another node in the second before that still finds
nothing. It also covers no workflow whose adapter does not report the BPMS' own id of it, and no workflow
started before the row existed.

That collision needs all three of these at once: a remote BPMS which reads from a lagging model, an operation
inside its visibility window (Camunda 8: ten seconds by default), and a node which knows nothing about the
workflow. How quickly a workflow finishes does not decide it. What decides it is whether an operation reaches a
node which did not start the workflow while that window is still open, and the more operations an application
moves, the more often that happens. An application which correlates a message right after starting a workflow,
from a load balancer's next node, may touch it in the second before the start was dispatched.

**The way out is a cache the nodes share**, and it is also the answer where the walk itself becomes the
bottleneck: one node writes the association when the workflow starts, every other node reads it, and the BPMS is
asked once per workflow instead of once per node.

**For Hazelcast that cache is shipped**, in
[hazelcast-shared-election-cache](https://github.com/vanillabp/hazelcast-shared-election-cache): add the
dependency, say where the other nodes are, and the nodes of your application form the cluster themselves, so
there is no component to install and none to operate. In Kubernetes they find each other through a headless
service, which needs neither multicast nor any address. Read its README for what a cluster which does not form
looks like in the log, because a node which finds nobody keeps working and shares nothing.

**On any other infrastructure you write the bean**, and that is the case this SPI was written for: one bean
implementing `io.vanillabp.integration.spi.WorkflowAdapterCache` on whatever the application already runs, Redis
or a table of your own. What it holds and what its methods have to promise is on
[the election cache](BPMS-migration#the-election-cache), and
[watching the cache](BPMS-migration#watching-the-cache) is how you tell whether yours is doing its job. There is
deliberately no registry VanillaBP keeps for you
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#25-a-workflow-is-located-by-asking-not-by-a-registry).

## A redelivery may reach another node

A BPMS hands out work it got no answer for again, and nothing makes it choose the node which handled it the
first time. That is a non-event, and the reason is where the record of a processed delivery lives: in your
database, next to the workflow aggregate, not in the node which wrote it. Whichever node receives the
redelivery reads the same record and answers from it instead of running your handler twice.

The same record also says which BPMS holds a task, so a `completeTask` from any node routes without asking
anybody. Both are described under
[a repeated delivery](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again).

Two things follow for a cluster. An application which switched the deduplication off
(`deduplicate-deliveries: false`) carries the repetition in its handlers, and on several nodes that means
handlers which are safe to run twice on two different JVMs. And the retention of the records
(`vanillabp.delivery.retention`) is a property of the store rather than of a node, so raising it affects the
cluster and one cleanup deletes by age across the whole table.

## A node which did not start a workflow waits differently

A remote BPMS answers questions from a read model which lags behind its own writes. VanillaBP knows that and
waits it out where it can: an operation on a workflow this node started is planned and retried until the BPMS
admits the workflow exists, bounded by the adapter's own window (Camunda 8:
[`workflow-visibility-timeout`](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#timeouts-and-worker-settings),
ten seconds by default; Camunda 7 has no lag at all, and what the engine behind the Process-Engine-API does is
that engine's business, see [choosing a BPMS](Choosing-a-BPMS)).

Seen from a node which neither started that workflow nor received a delivery for it, there is no window to
speak of. What buys the patience is the record in the cache rather than the clock, so a node without the record
does not wait a shorter time, it does not wait at all. For an operation on the workflow itself the row written
when the workflow started stands in for the record, because it is in your database and every node reads it. Which makes the two levers one lever: share the cache,
and a node's patience stops depending on which node did the starting. Everything an adapter can and
cannot be asked while its BPMS catches up is on
[adapters which can only guess](BPMS-migration#adapters-which-can-only-guess).

## A node which goes away may leave work behind

Nothing notifies another node about an outbox entry, and that is deliberate rather than missing. The node which
writes an entry is awake by definition and dispatches it itself, right after its own commit. A node which sleeps
through that write loses nothing, because nobody was waiting for that node in particular - every node can serve
every workflow. So a cluster needs no notification between its nodes, and a database notification such as
Postgres `LISTEN/NOTIFY` would buy nothing while costing the portability VanillaBP promises across the databases
it supports and across MongoDB.

What is left is a node which goes AWAY between writing work down and doing it: an entry it inserted, a retry it
rescheduled, or an entry it was in the middle of dispatching, while the other nodes sleep until a time computed before that entry existed. A crash and a graceful
shutdown are the same case here, because stopping ends the poller and leaves whatever it had not dispatched.

An entry a node took carries the claim of that node, and the claim is what keeps the other nodes off it from the
moment it was taken until the dispatch is over - however long that is, because the node holding it pushes the
moment along. An entry still waiting for its turn is held the same way. A node which disappears stops pushing, so
the claim runs out one `vanillabp.outbox.attempt-frequency` after its last sign of life and the next poll of any
node takes the entry over. Which node that is does not matter, and the operation reaches the BPMS once rather than
twice, because no two nodes ever hold one entry at the same moment.

`vanillabp.outbox.poll-interval` is what covers it, and it covers nothing else. It is the longest a poller sleeps
while its own store owes nothing, ten seconds by default, which is the rhythm every VanillaBP application polled
at before the sleeping existed. Raising it to minutes is how a cluster stops paying for polls it does not need,
and the only thing it costs is how soon the remaining nodes pick up the work of a node which died. Nothing else
gets later: an entry with a due time is dispatched at that due time, cap or no cap.

Which makes the sizing question a short one. How long may the work of one lost node wait before somebody notices?
That is your cap. It is not the answer to how late an ordinary entry may go out, and reading it that way is the
one mistake which gives the whole saving back.

## What else the second node changes

The retention cleanup of the delivery records runs in every node, and it deletes by age across the whole table
rather than by anything a node owns, so two nodes cleaning up at the same moment remove the same expired rows
and nothing else. What the period has to cover is on
[how long a delivery is remembered](Workflow-tasks#how-long-a-delivery-is-remembered), and the part nobody can
compute for you gets longer with a rolling deployment: a node which is down refreshes nothing.

The housekeeping of the outbox is the one thing only ONE node does. It removes the dispatched entries whose
retention has passed and the payloads no entry names, in a window at night, and it works out how much fits by
measuring what it does - two nodes doing that at once would each measure the other's work. A node therefore
writes a claim into the store's own database, in the table `VANILLABP_HOUSEKEEPING` or the collection
`vanillabp-housekeeping`, and the others leave that store alone until the window closes. The claim is per STORE,
so an application in a migration may have its JPA outbox house-kept by one node and its MongoDB outbox by
another. Two consequences for a cluster: a node which dies inside the window holds its store until the window
ends, which costs the rest of that night, and a cluster which is scaled to zero at four in the morning does not
house-keep at all that night. Nothing catches either of them up; the three gauges on
[whether the housekeeping window is wide enough](Observability#whether-the-housekeeping-window-is-wide-enough)
are where a missed night is read.

The metrics are per node, which is what a scrape expects. A counter of the cluster is the sum your monitoring
builds, not something VanillaBP aggregates, so an alert on
[the counters worth watching](Observability) is written against that sum.
