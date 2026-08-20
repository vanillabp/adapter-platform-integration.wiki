# Observability

VanillaBP measures what it does with your work and tells you which workflow every log line belongs to. Nothing here needs configuration: metrics appear where your application brings Micrometer, health appears where your platform has a health endpoint, and the logging context is always set.

## Is my application delivering, or is it stalled?

This is the question to answer first at three in the morning, and it needs one number: the rate of `vanillabp.task.deliveries`.

A remote BPMS hands work to your application by polling or streaming, and the poll is the application's, not the BPMS'. So a system with nothing to do and a system whose handlers are all blocked look exactly the same from outside: no traffic, no errors, no incidents. Camunda 8 makes this concrete. While a handler occupies an execution slot, the client stops asking for work, and the backlog sits in the cluster where the application never sees it.

The delivery counter separates the two cases. A rate of zero on a process which normally runs means either nobody started a workflow or nobody is finishing one, and the second suspicion is answered by `vanillabp.task.delivery.duration`: if its count stays flat while the maximum grows, handlers are running and not returning. Alert on the rate of the counter per workflow module, and look at the timer when it drops.

Two more numbers say why. `vanillabp.task.redeliveries.deduplicated` rising means the BPMS hands the same task out again, which on a remote BPMS usually means the lock is shorter than the handler needs. `vanillabp.outbox.pending` growing means your application committed work the BPMS never accepted, which is what a broken connection looks like from this side.

## The metrics

They are published through [Micrometer](https://micrometer.io), which both platforms ship: Spring Boot's Actuator exposes whatever Micrometer knows, and Quarkus does the same through its Micrometer extension. VanillaBP does not bring Micrometer itself. Without it on the classpath nothing is registered and nothing fails.

Every name starts with `vanillabp.`, and where a measurement happened is a tag, never part of the name. The tags are values your deployment fixes, so the number of time series a process can produce is bounded by what you deployed. An aggregate id, a job key or a delivery id is never a tag; those belong in the log, which is what the [MDC keys](#the-logging-context) below are for.

| Meter | Type | Tags | What it answers |
|---|---|---|---|
| `vanillabp.task.deliveries` | counter | `adapter`, `workflow.module`, `bpmn.process`, `task.definition`, `outcome` | Is work arriving, and how does it end? `outcome` is one of `completed`, `pending` (a `@TaskId` task waiting for its asynchronous completion), `bpmn-error` (the handler threw a `TaskException`) and `failed` (anything else, so the transaction rolled back and the BPMS gets the task back) |
| `vanillabp.task.delivery.duration` | timer | `adapter`, `workflow.module`, `bpmn.process`, `task.definition` | How long a handler takes, measured around the transaction VanillaBP opens for it. A slow handler is visible as a slow handler, not as a quiet system |
| `vanillabp.task.redeliveries.deduplicated` | counter | `adapter`, `workflow.module`, `bpmn.process`, `task.definition` | How often a repeated delivery was answered from the delivery record instead of running your method again (see [inbound idempotency](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)). A rising rate points at a lock which is too short |
| `vanillabp.outbox.pending` | gauge | `store` | How many phase-two calls are waiting to be dispatched. Published only by the stores which can count them, which is every store VanillaBP ships. Counting is a query, so the number is held for `vanillabp.metrics.gauge-cache`, see [looking is free](#looking-is-free) |
| `vanillabp.outbox.dispatches` | counter | `operation` | How much the outbox is doing, per [phase-two operation](Starting-workflows) |
| `vanillabp.outbox.retries` | counter | `operation` | Dispatches of an entry which was attempted before. A few are normal, a rising share is not |
| `vanillabp.outbox.failures` | counter | `operation`, `permanent` | Failed dispatches. `permanent=true` is the adapter saying that repeating cannot help, so the entry is blocked right away |

The election cache of [BPMS migration](BPMS-migration) publishes its own meters under `vanillabp.workflow.adapter.cache.*`, and your BPMS adapter may add more. Camunda 8 bridges its client's job counters and reports its execution slots, for instance; see [your adapter's wiki](BPMS-adapters).

### Reading the counter and the timer together

Both meters count the same deliveries, which looks redundant until you need them apart. The counter carries the outcome and the timer does not, so the counter answers "how many failed" and the timer answers "how long did it take", and neither has to be sliced by the other. A backend which prefers one meter can use `vanillabp.task.delivery.duration`'s count and ignore the other.

## Looking is free

Reading a metric never costs more than reading a number. That is a promise rather than a
happy accident, and it needs saying because the opposite is easy to build by mistake.

Almost everything on this page is a number VanillaBP already holds: a counter it
increments, a timer it records into, the size of a map. A gauge is different. It has no
value of its own, it is a question asked at the moment somebody collects, and one of the
gauges here has to ask a database how many rows are waiting. Prometheus asks every fifteen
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
somebody, in which case it goes through the same mechanism. Camunda 8's execution-slot
gauges are the first kind: they read a semaphore, which is why they are exact rather than
held.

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

What else is configurable are the individual checks a BPMS adapter performs, for instance
how long Camunda 8 waits for its cluster to answer the health question. Those keys live in
the adapter's wiki.
