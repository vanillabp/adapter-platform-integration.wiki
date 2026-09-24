VanillaBP measures what it does with your work and tells you which workflow every log line belongs to. Nothing here needs configuration: metrics appear where your application brings Micrometer, health appears where your platform has a health endpoint, and the logging context is always set.

1. [Is my application delivering, or is it stalled?](#is-my-application-delivering-or-is-it-stalled)<br>
   The one number to alert on at three in the morning, and the two which say why it dropped.
1. [A sleeping outbox looks even quieter](#a-sleeping-outbox-looks-even-quieter)<br>
   How to tell a system which has nothing to do from one which stopped, once the poller sleeps for minutes.
1. [The metrics](#the-metrics)<br>
   Every meter VanillaBP publishes, with its tags and the question it answers.
1. [Looking is free](#looking-is-free)<br>
   Why reading a metric never turns into load on the system you are watching, and the one property behind that.
1. [Starting is not free either, but the price stays the same](#starting-is-not-free-either-but-the-price-stays-the-same)<br>
   What a boot asks your BPMS, and why it asks as much on its thousandth boot as on its first.
1. [Health](#health)<br>
   Where the adapters' answers about their BPMS appear, and what an UNKNOWN there means.
1. [The logging context](#the-logging-context)<br>
   The six MDC keys around every delivery, and a log pattern you can paste.
1. [Almost no configuration](#almost-no-configuration)<br>
   What is left to set, which is almost nothing, and where the rest lives.

## Is my application delivering, or is it stalled?

This is the question to answer first at three in the morning, and it needs one number: the rate of `vanillabp.task.deliveries`.

A remote BPMS hands work to your application by polling or streaming, and the poll is the application's, not the BPMS'. So a system with nothing to do and a system whose handlers are all blocked look exactly the same from outside: no traffic, no errors, no incidents. Camunda 8 makes this concrete. While a handler occupies an execution slot, the client stops asking for work, and the backlog sits in the cluster where the application never sees it.

The delivery counter separates the two cases. A rate of zero on a process which normally runs means either nobody started a workflow or nobody is finishing one, and the second suspicion is answered by `vanillabp.task.delivery.duration`: if its count stays flat while the maximum grows, handlers are running and not returning. Alert on the rate of the counter per workflow module, and look at the timer when it drops.

Two more numbers say why. `vanillabp.task.redeliveries.deduplicated` rising means the BPMS hands the same task out again, which on a remote BPMS usually means the lock is shorter than the handler needs; its sibling `vanillabp.task.redeliveries.concurrent` counts the repeats which arrived too early even for that, while the first handler was still running, and those are the ones which ran your method a second time. `vanillabp.outbox.pending` growing means your application committed work the BPMS never accepted, which is what a broken connection looks like from this side. Watch `vanillabp.outbox.blocked` next to it: an entry a store gave up on leaves the pending gauge, so a backlog which stops growing may be a backlog which was given up on.

## A sleeping outbox looks even quieter

Raising `vanillabp.outbox.poll-interval` makes a quiet application quieter than it used to be. The poller now asks
its store when the earliest entry it owes something to is due and sleeps until then, so an application waiting in
a timer issues no database statement and writes no log line for minutes. That is the saving, and it takes one
signal away from whoever is watching: a poller which asked every ten seconds was a heartbeat, and a heartbeat
which stops is an alarm.

What replaces it is the same pair of numbers as above, read the other way round. `vanillabp.outbox.pending` is the
one to watch: a sleeping poller has nothing pending, so a gauge at zero IS the quiet case, and a gauge which
stands at the same number above zero for longer than the cap is the stalled case. A poller which sleeps cannot
leave work waiting, because the sleep is computed from that work.

So the three states tell themselves apart without a heartbeat:

| `vanillabp.outbox.pending` | What it means |
|---|---|
| zero | nothing to dispatch, and the silence is the feature |
| rising | the application is committing work faster than its BPMS accepts it |
| standing still above zero for longer than the cap | entries which are due and not going out, which is the case to page on |

Alert on the last row rather than on the absence of traffic, and give the threshold a little more than the cap so
a single long sleep does not fire it. `vanillabp.outbox.blocked` stays the other half of the picture, for the same
reason as above: an entry a store gave up on leaves the pending gauge, so a backlog which stops growing may be a
backlog nobody is going to deliver.

Reading the last row off the count alone takes a memory: the number has to be compared with what it was a minute
ago, and a backlog which is worked off as fast as it grows stands just as still.
`vanillabp.outbox.oldest.pending.age` says it in one value. It is the age of the oldest entry which is still
waiting, in seconds, so it grows as long as that entry waits and drops when the entry goes out. Zero means nothing
waits. Alert on it above a threshold of your own, a few times `vanillabp.outbox.attempt-frequency` to start with,
and read `vanillabp.outbox.pending` next to it to see how much is behind that oldest entry.

`vanillabp.outbox.dispatch.lag` answers the other half of the same question: how long the entries which did go out
had waited. A rising lag next to a flat backlog is an outbox which still works and has become slower.

One store publishes no age: gruelbox, which a Spring Boot application on JPA can
[opt into](Spring-Boot-integration#what-the-stores-do-differently). Its table keeps no moment of writing, and the
entries most likely to be old are the ones whose moment it has overwritten, so nothing is published rather than a
number which looks young. There `vanillabp.outbox.pending` and the rule above stay what you alert on.

A thread dump answers the same question directly, and it is worth knowing where to look. The poller runs on a
daemon thread named `vanillabp-outbox`, one per store, and a thread waiting in its scheduled executor is a
sleeping poller. A thread which is not there at all is a poller which never started, which is a different defect
and one the startup log names. Next to the poller of a store VanillaBP wrote itself stand the threads it
dispatches on,
`vanillabp-outbox-dispatch-0` and upwards, and those are idle while nothing is going out (see
[several entries leave at the same time](Spring-Boot-integration#several-entries-leave-at-the-same-time)).

## The metrics

They are published through [Micrometer](https://micrometer.io), which both platforms ship: Spring Boot's Actuator exposes whatever Micrometer knows, and Quarkus does the same through its Micrometer extension. VanillaBP does not bring Micrometer itself. Without it on the classpath nothing is registered and nothing fails.

Every name starts with `vanillabp.`, and where a measurement happened is a tag, never part of the name. The tags are values your deployment fixes, so the number of time series a process can produce is bounded by what you deployed. An aggregate id, a job key or a delivery id is never a tag; those belong in the log, which is what the [MDC keys](#the-logging-context) below are for.

| Meter | Type | Tags | What it answers |
|---|---|---|---|
| `vanillabp.task.deliveries` | counter | `adapter`, `workflow.module`, `bpmn.process`, `task.definition`, `outcome` | Is work arriving, and how does it end? `outcome` is one of `completed`, `pending` (a `@TaskId` task waiting for its asynchronous completion), `bpmn-error` (the handler threw a `TaskException`) and `failed` (anything else, so the transaction rolled back and the BPMS gets the task back) |
| `vanillabp.task.delivery.duration` | timer | `adapter`, `workflow.module`, `bpmn.process`, `task.definition` | How long a handler takes, measured around the transaction VanillaBP opens for it. A slow handler is visible as a slow handler, not as a quiet system |
| `vanillabp.task.redeliveries.deduplicated` | counter | `adapter`, `workflow.module`, `bpmn.process`, `task.definition` | How often a repeated delivery was answered from the delivery record instead of running your method again (see [inbound idempotency](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)). A rising rate points at a lock which is too short |
| `vanillabp.task.redeliveries.concurrent` | counter | `adapter`, `workflow.module`, `bpmn.process`, `task.definition` | How often a repeated delivery arrived while the delivery it repeats was still running, so no record existed yet and your method ran twice (see [inbound idempotency](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)). Each one also writes a WARNING naming the task, the workflow, the adapter and the delivery key |
| `vanillabp.task.elections.from.record` | counter | `adapter`, `workflow.module`, `bpmn.process`, `operation` | How often the BPMS which holds a task was read from that task's delivery record instead of being asked for, see [the record also says which BPMS holds the task](Workflow-tasks#the-record-also-says-which-bpms-holds-the-task). Only the answers are counted; read it against how many of your calls name a task at all, and see [what the missing half would mean](#why-nothing-counts-the-elections-which-walked) |
| `vanillabp.outbox.pending` | gauge | `store` | How many phase-two calls are waiting to be dispatched. Published only by the stores which can count them, which is every store VanillaBP ships. Counting is a query, so the number is held for `vanillabp.metrics.gauge-cache`, see [looking is free](#looking-is-free) |
| `vanillabp.outbox.oldest.pending.age` | gauge | `store` | How long the oldest phase-two call has been waiting for its dispatch, in seconds. Zero means nothing waits, and no value at all means the store cannot say. Every store VanillaBP ships publishes it except gruelbox, the one an application opts into, which keeps no moment of writing. Asking is a query, so the number is held for `vanillabp.metrics.gauge-cache`, see [looking is free](#looking-is-free) |
| `vanillabp.outbox.dispatch.lag` | timer | `store`, `outcome` | How long an entry waited, from the moment it was written to the end of its dispatch. `outcome` is `succeeded` or `failed`: an attempt which failed is measured as well, because the operation is still owed, and the attempt after it is measured from the same moment again |
| `vanillabp.outbox.dispatches` | counter | `operation` | How much the outbox is doing, per [phase-two operation](Starting-workflows) |
| `vanillabp.outbox.retries` | counter | `operation` | Dispatches of an entry which was attempted before. A few are normal, a rising share is not |
| `vanillabp.outbox.failures` | counter | `operation`, `permanent` | Failed dispatches. `permanent=true` is the adapter saying that repeating cannot help, so the entry is blocked right away |
| `vanillabp.outbox.blocked` | counter | `store`, `operation`, `permanent` | How many entries a store gave up on, so the operation they carry will not happen until somebody repairs the entry. This is the one to alert on: `vanillabp.outbox.pending` FALLS at that moment, because a blocked entry stops waiting, so the number an operator watches moves as if things had got better. `permanent=true` is the adapter saying that repeating could not have helped, everything else ran out of `vanillabp.outbox.block-after-attempts` |
| `vanillabp.outbox.discarded` | counter | `operation` | How often an operation your application asked for was not planned, because one of the same idempotency key was still waiting for its dispatch. Anything above zero is worth looking at, see [something did not happen and nobody knows whether that was right](#something-did-not-happen-and-nobody-knows-whether-that-was-right) |

The election cache of [BPMS migration](BPMS-migration) publishes what the election asked of it under `vanillabp.workflow.adapter.cache.*` and what the cache implementation knows about itself under a prefix naming that implementation (the default: `vanillabp.inmemory.election.cache.*`), and your BPMS adapter may add more, which its own wiki lists. Camunda 8 bridges its client's job counters and reports its execution slots, for instance; see [your adapter's wiki](BPMS-adapters).

### Something did not happen and nobody knows whether that was right

`vanillabp.outbox.discarded` is the one counter here which is not about how the system is doing. It counts operations which were dropped: your application asked for a message to be correlated or a workflow to be started, and the outbox found an operation of the same idempotency key still waiting for its dispatch, so it refused the second one. VanillaBP cannot say which of two things happened. Either the same call reached it twice and the first one is still on its way, in which case nothing is lost, or it was a second, legitimate operation, in which case the BPMS will never hear about it and a workflow is now waiting for a message nobody sends again. The WARN which comes with every increment names both causes for the same reason.

That is why the number is worth an alarm even though it may be harmless. A workflow waiting for a message which will never arrive is otherwise found when somebody notices weeks later that an order was never shipped, and this counter puts that in the same hour it happened. Alert on any increase, per workflow module, then read the WARN it belongs to: it names what was dropped, the workflow it belonged to, and it says whether the operation was planned inside an activation of your BPMS, because the remedy differs. If the cause is a scope which repeats, a loop correlating the same message twice in one pass or an endpoint called again, the fix is on the application's side and is described in [correlating from outside a task handler](Message-correlation#correlating-from-outside-a-task-handler): vary the correlation id per round or per element instead of using one id for the whole loop.

### Why nothing counts the elections which walked

`vanillabp.task.elections.from.record` has no sibling counting the calls which asked a BPMS after all, and that is deliberate. A delivery-record store which cannot be queried by a task answers nothing, which looks exactly like a task no record was ever written for, and a counter cannot tell the two apart. Counting both as a miss would report a problem in deployments which have none.

So the counter is a rate to read against your own traffic: how many of your calls name a task at all. Where the two are close, the record is answering nearly everything and every one of those answers is a round trip your application did not pay for. Where the counter stays near zero although your application completes tasks, the reason is on the list in [the record also says which BPMS holds the task](Workflow-tasks#the-record-also-says-which-bpms-holds-the-task): no store, deduplication switched off, a retention which has passed, or an engine which writes no records because it delivers inside your transaction.

### Reading the counter and the timer together

Both meters count the same deliveries, which looks redundant until you need them apart. The counter carries the outcome and the timer does not, so the counter answers "how many failed" and the timer answers "how long did it take", and neither has to be sliced by the other. A backend which prefers one meter can use `vanillabp.task.delivery.duration`'s count and ignore the other.

## Looking is free

Reading a metric never costs more than reading a number. That is a promise rather than a
happy accident, and it needs saying because the opposite is easy to build by mistake. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#18-reading-a-metric-costs-no-more-than-reading-a-number)

Almost everything on this page is a number VanillaBP already holds: a counter it
increments, a timer it records into, the size of a map. A gauge is different. It has no
value of its own, it is a question asked at the moment somebody collects, and two of the
gauges here have to ask a database: how many rows are waiting, and how long the oldest of
them has been there. Prometheus asks every fifteen
seconds by default. A dashboard somebody left open asks as well. A second collector asks
too, and every instance of your application answers each of them separately. Left alone,
that turns watching the outbox into load on the outbox, which is a rotten thing to happen
to somebody who is only trying to find out what is going on.

So a measurement that costs something is taken at most once per
`vanillabp.metrics.gauge-cache` and everybody who asks in between gets the number that
came back. Ten seconds by default: one collection interval, a little under Prometheus'
scrape, so every scrape still gets a measurement of its own while everything asking
alongside it reads for free.

| Property | Scope | Default | What it decides |
|---|---|---|---|
| `vanillabp.metrics.gauge-cache` | global | `PT10S` | How long the measurement of a gauge which has to ask somebody is reused before it is taken again. Raise it where the query is heavier than counting rows, lower it where a backlog has to become visible faster than your scrape interval. `PT0S` measures on every collection, which is what a test wants when it has just changed something and needs to see it |

Two details worth knowing. Collectors arriving at the same moment produce one measurement
and not one each, so a scrape storm cannot multiply into a query storm. And a measurement
which fails is reported as absent for the rest of the window rather than as a zero, so a
database which was briefly away leaves a gap in the graph and is back in the next window,
without having been hammered meanwhile.

The rule holds for BPMS adapters too. A gauge an adapter contributes either reads
something it already has in memory, in which case there is nothing to hold, or it asks
somebody, in which case it goes through the same mechanism. A gauge counting the execution
slots of a worker pool is the first kind: it reads a semaphore, which is why such a meter is
exact rather than held.

## Starting is not free either, but the price stays the same

A start of an application does a round of asking before it serves anything. It wants to know
which versions of your processes the BPMS still holds and whether you still serve them, whether
the ids in your configuration are the ids your persisted state was written for, and whether an
upgrade from version 1 left tasks open that VanillaBP has no record of. Every one of those
answers comes out of somewhere which grows: an engine's runtime table, a cluster's secondary
storage, the three tables VanillaBP owns. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#19-a-start-asks-for-numbers-and-asks-as-many-questions-on-the-last-day-as-on-the-first)

So the same promise as above holds one level up. A start asks for numbers, and it asks as many
of them on its thousandth boot as on its first. `COUNT(*)` and `DISTINCT` are the database's
work, a search reads the total the cluster counted rather than transferring a page of it, and a
question about whether anything at all is open carries a row limit, because reading the first
row of an unlimited result set is not the same as asking for one row - a JDBC driver decides for
itself how much it fetches first, and PostgreSQL's fetches everything.

What that buys you: the seconds your boot spends in VanillaBP today are the seconds it will
spend in two years, with the same processes deployed. You will not find out one morning that the
readiness probe stopped being generous enough, without anybody having changed anything.

One number is allowed to grow, and you can see it coming. A BPMS keeps every version of a
process it was ever given, and the check for old versions reads the model of each version older
than the one you just deployed and asks how many workflows are still on it. Deploy a changed
model every fortnight for two years and that is fifty versions, so fifty models read per BPMN
process, per boot. It grows with your deployments and not with your workload, which is why it is
yours to bound: `vanillabp.adapters.<id>.outfaded-versions` tells VanillaBP which versions have
stopped being interesting, and it stops asking about them.

## Health

Each BPMS adapter can answer what it currently knows about its BPMS, and VanillaBP publishes those answers under the name `vanillabp`.

- Spring Boot: the health component `vanillabp` of `/actuator/health`, present as soon as your application has Spring Boot's health support on the classpath.
- Quarkus: the readiness check `vanillabp` of `/q/health/ready`, present as soon as your application uses the SmallRye Health extension. Readiness rather than liveness, because an unreachable BPMS means this instance cannot do its work, not that the JVM is broken. Restarting it would change nothing.

Two rules keep the endpoint honest.

An adapter which is not configured yet reports UNKNOWN, and that does not make your application unhealthy. Configuring VanillaBP is meant to be a dialog across restarts, the application boots with a guiding warning on purpose, and an incomplete configuration must not read as an outage. Spring Boot answers UNKNOWN with HTTP 200; MicroProfile Health knows only UP and DOWN, so Quarkus reports UP and puts the real status into the data.

An adapter which checks nothing at all is absent from the output rather than reported as healthy. Nobody looked, so nothing is claimed.

Every entry is named after the adapter id and carries what the adapter supplied, the address above all. That is deliberate: the endpoint alone should tell you which system is meant, without anyone opening the application's configuration first.

```json
{
  "status": "DOWN",
  "components": {
    "vanillabp": {
      "status": "DOWN",
      "details": {
        "camunda8": {
          "status": "DOWN",
          "type": "camunda8",
          "description": "The cluster did not answer within PT2S",
          "address": "http://localhost:8080"
        }
      }
    }
  }
}
```

## The logging context

VanillaBP puts six MDC keys around every task delivery and around every phase-two dispatch out of the outbox. Everything your handler logs carries them, so a log search can follow one workflow through a system without your code passing anything around.

| Key | Value |
|---|---|
| `vanillabp.adapter` | The id of the adapter, and therefore of the BPMS instance, the work came from |
| `vanillabp.workflow.module` | The workflow module owning the BPMN process |
| `vanillabp.bpmn.process` | The BPMN process id as you wrote it, without any prefix a name-clash-avoidance mode applies |
| `vanillabp.workflow.aggregate.id` | The id of the workflow aggregate, which is the id of the workflow. This is the value to search by |
| `vanillabp.task.definition` | The task definition delivered. Absent outside a task delivery |
| `vanillabp.delivery.id` | What the BPMS calls this delivery, for instance a Camunda 8 job key. Two log lines of one delivery share it and a redelivery repeats it. Absent where the BPMS does not name its deliveries |

The keys are set in the core, so they are the same on every BPMS. Camunda documents MDC keys around its own handler, but its 8.9 client sets none of them.

VanillaBP restores the previous values of exactly these six keys when a delivery ends, on the failure path as well, and touches nothing else in the MDC. A thread your application uses for other work looks afterwards the way it looked before.

### A log pattern to paste

Logback, for a text log:

```xml
<pattern>%d{HH:mm:ss.SSS} %-5level [%X{vanillabp.workflow.module:-}/%X{vanillabp.bpmn.process:-} %X{vanillabp.workflow.aggregate.id:-} %X{vanillabp.task.definition:-}] %logger{36} - %msg%n</pattern>
```

Quarkus, in `application.yaml`:

```yaml
quarkus:
  log:
    console:
      format: "%d{HH:mm:ss.SSS} %-5p [%X{vanillabp.workflow.module}/%X{vanillabp.bpmn.process} %X{vanillabp.workflow.aggregate.id} %X{vanillabp.task.definition}] %c{2.} - %s%e%n"
```

If you log JSON, the keys land in the output on their own: Logback's `LogstashEncoder` and Quarkus' `quarkus-logging-json` both write the whole MDC.

## Almost no configuration

There is one property on this page, `vanillabp.metrics.gauge-cache` above, and it exists to
keep a promise rather than to offer a choice. Everything else needs nothing: metrics are on
where Micrometer is present, health is on where the platform's health support is present,
and the logging context is always set because it costs one try-with-resources per delivery.

What else is configurable are the individual checks a BPMS adapter performs, for instance how
long it waits for its BPMS to answer the health question. Those keys live in the adapter's
wiki.
