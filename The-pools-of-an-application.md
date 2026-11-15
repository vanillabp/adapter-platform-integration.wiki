Under load, a VanillaBP application runs out of something before it runs out of CPU. That something is
one of a few pools: the database connections, the threads of the outbox, the threads which deliver your
tasks, and the heap. If you only want to know which one runs out in your application, measure it. The
blueprint [`module-under-load`](https://github.com/vanillabp-blueprints/module-under-load-springboot) raises
the load step by step and names the pool which ran out first, with the setting to change.

The one rule to remember: every thread which works on a workflow holds a database connection while it works.
So the connection pool has to be larger than the threads which may draw from it at the same time. Count
them with the table in [what draws from the connection pool](#what-draws-from-the-connection-pool).

1. [The pools and what depends on what](#the-pools-and-what-depends-on-what)<br>
   A picture of the pools, and which of them waits for which.
1. [What draws from the connection pool](#what-draws-from-the-connection-pool)<br>
   The threads which hold a connection while they work, and the setting behind each of them.
1. [The dispatch stage of the outbox](#the-dispatch-stage-of-the-outbox)<br>
   Why a start, a message and a completed user task go through a queue of their own.
1. [The delivery of a task](#the-delivery-of-a-task)<br>
   Which thread runs your `@WorkflowTask` method, and what it holds meanwhile.
1. [What each adapter adds](#what-each-adapter-adds)<br>
   The job executor of an embedded engine, and the execution slots of a remote one.
1. [The heap](#the-heap)<br>
   The one pool which tells a limit from a defect.
1. [Reading a limit](#reading-a-limit)<br>
   Which meter rises first, and which setting it names.

## The pools and what depends on what

```mermaid
flowchart LR
    callers["Your callers<br>(web requests, consumers)"]
    outbox["Outbox dispatch threads<br>vanillabp.outbox.dispatch-threads"]
    delivery["Task delivery threads<br>job executor or execution slots"]
    bpms["The BPMS"]
    pool[("Connection pool<br>of the aggregates' database")]

    callers -- "start, message, completion<br>written as an outbox entry" --> outbox
    outbox -- "hands the operation over" --> bpms
    bpms -- "hands out a task" --> delivery
    callers -. "one connection each" .-> pool
    outbox -. "one connection each" .-> pool
    delivery -. "one connection each" .-> pool
```

Three groups of threads work on your workflows. Your own callers start workflows, correlate messages and
complete user tasks. VanillaBP does not hand these operations to the BPMS in the caller's transaction. It
writes an outbox entry, and the outbox threads hand it over after the commit. The BPMS then hands tasks back to
your application, and a delivery thread runs your `@WorkflowTask` method. All three groups hold a connection of
the same pool while they work, because all of them read or write workflow aggregates.

So the pools depend on each other in one direction: everything waits for the connection pool. If the pool is
too small, every other pool looks slow, and raising their thread counts only makes more threads wait for a
connection.

## What draws from the connection pool

| Who | How many at most | The setting |
|---|---|---|
| your callers: web requests, message consumers, schedulers | as many as your web server or consumer runs at once | the threads of your web server or consumer |
| the outbox dispatch threads | four | `vanillabp.outbox.dispatch-threads` |
| the delivery threads of an embedded engine (Camunda 7 and its forks) | the job executor pool, three to ten threads by default | the job executor of the engine, see your adapter's wiki |
| the delivery threads of a remote engine (Camunda 8) | the execution slots, four by default | `vanillabp.adapters.<adapter-id>.worker-threads` |
| the housekeeping of the outbox and of the delivery records | one, in its window at night or once an hour | `vanillabp.outbox.housekeeping.start` and `.end` |

The sum of the second column is the number of connections your application may want at the same time. A pool
which is smaller than that is fine as long as the threads do not all work at once. Under load they do.

The pool itself is configured by your platform, not by VanillaBP: `spring.datasource.hikari.maximum-pool-size`
on Spring Boot (ten by default) and `quarkus.datasource.jdbc.max-size` on Quarkus (twenty by default). An
embedded engine may use a database of its own. Then its job executor draws from that database's pool instead,
and only the threads which touch the aggregates count here.

## The dispatch stage of the outbox

Every operation your application asks the BPMS for is first an outbox entry: starting a workflow, correlating a
message, completing or cancelling a user task. The entry is written in your transaction, so a rollback takes the
operation with it. After the commit, one of the dispatch threads hands it to the BPMS. Why it works this way is
in [Starting workflows](Starting-workflows).

This is a stage of its own, with its own limit. The workflow aggregate decides which dispatch thread takes an
entry. So the operations of one workflow keep their order, and different workflows run at the same time. Four
threads is the default. Each holds a connection while it works. If your callers write entries faster than four
threads hand them over, the entries wait. Two meters show it: `vanillabp.outbox.pending` grows, and
`vanillabp.outbox.oldest.pending.age` grows with it. A pending count which grows while the age stays small is a
burst which the outbox works off. A growing age is a limit.

An application coming from version 1 did not have this stage. On Camunda 7 the engine calls ran on the job
executor, on Camunda 8 on the thread which committed. [What the upgrade costs under
load](Migrating-from-version-1#what-the-upgrade-costs-under-load) says what this changes for you.

## The delivery of a task

A `@WorkflowTask` method runs in a transaction which VanillaBP opens around it, or, on an embedded engine, in the
engine's own transaction. VanillaBP loads the aggregate, runs your method, saves the aggregate and writes the
record of the delivery in that one transaction. The thread holds one connection for all of it, for as long as
your method runs. A method which waits for a slow neighbour system holds the connection and the thread while it
waits.

So the time a handler takes multiplies with the load. Ten deliveries per second of a handler which takes 200
milliseconds keep two threads and two connections busy all the time. The same handler at one second keeps ten
busy. `vanillabp.task.delivery.duration` says how long your handlers take, see
[Observability](Observability#the-metrics).

## What each adapter adds

An embedded engine (Camunda 7, Operaton, CIB seven) delivers tasks on its job executor. That is a thread pool of
the engine, and it also runs the timers, the asynchronous continuations and the retries of every workflow of
that engine. One adapter id is one engine with one job executor. The adapter's wiki says how large it is and
what a blocking handler costs there, for
[Camunda 7](https://github.com/vanillabp/camunda7-adapter/wiki/Configuration#what-a-handler-may-assume-about-its-thread).
On these engines the dispatch threads of the outbox are a second pool next to the job executor, not a
replacement.

A remote engine (Camunda 8) hands out work to workers which poll its cluster. A handler holds one of the
execution slots of its adapter id, four by default, across every workflow module the adapter serves. The adapter
publishes `vanillabp.camunda8.execution.slots.in.use` and `vanillabp.camunda8.execution.slots.configured`. When
the first one sits at the second one, handlers wait for a slot. The
[Sizing](https://github.com/vanillabp/camunda8-adapter/wiki/Sizing) page of the adapter has the four numbers to
work out, among them the connection pool of the client to the cluster.

## The heap

Each workflow in flight holds a little memory: its aggregate while a task runs, its outbox entry while it waits,
the state of its delivery. More workflows in flight need more heap. If the heap is too small for them, the JVM
spends more and more of its time collecting garbage, and the work done stops rising. That is a limit, and the
answer is a larger heap (`-Xmx`).

The live set tells it from a defect. The live set is what the heap still holds right after a full collection.
Under load it grows with the work in flight and shrinks again when the work is done. A live set which is larger
after all work is done than before the load started means something keeps what it should let go. No setting
fixes that.

## Reading a limit

A limit is a knee. Raise the offered load step by step, and at some step the work done stops rising with it.
At that moment one queue starts to rise and keeps rising. That queue is the pool which ran out:

| What rises first | The pool | What to change |
|---|---|---|
| threads waiting for a connection (`hikaricp.connections.pending`, `agroal.awaiting.count`) | the connection pool | the size of the pool, or fewer threads which draw from it |
| `vanillabp.outbox.oldest.pending.age`, together with `vanillabp.outbox.pending` | the dispatch stage | `vanillabp.outbox.dispatch-threads` |
| `vanillabp.camunda8.execution.slots.in.use` at the configured number | the execution slots | `vanillabp.adapters.<adapter-id>.worker-threads` |
| the share of time spent collecting garbage, with a flat live set | the heap | `-Xmx` |
| the live set, from step to step and after the load | none | a defect, look for what keeps the objects |

Raise one thing at a time and measure again. The next pool turns at a higher load, and the table names it as
well. Compare measurements of the same machine only. A machine shared with other work moves the same work by
about half between two runs, more than most changes would.

Drive the load from another process, and read the meters from outside, as a monitoring system does. A driver
in the JVM of the application takes CPU from it, and the garbage of its threads counts as the application's,
so the last two rows of the table would measure the driver as well. The blueprint runs its driver in a
simulator of its own for this reason.

What load VanillaBP is built for, and what it is not built for, is on
[What VanillaBP is sized for](What-VanillaBP-is-sized-for).
