Most business processes wait somewhere: a cooling-off period before an offer goes out, a deadline after which a
request is chased. BPMN writes that waiting as a timer, and the BPMS does the waiting. Nothing of your application
runs meanwhile, no thread of yours and no scheduler of yours.

VanillaBP has no timer of its own. There is no annotation for one and no method on `ProcessService`, because a
timer belongs to the model and the engine below the adapter executes it. What VanillaBP contributes is the value
such a timer reads, since that value comes out of your workflow aggregate.

1. [The three forms a timer takes](#the-three-forms-a-timer-takes)<br>
   What BPMN lets a timer say, and the two questions it leaves to the engine.
1. [Where a timer sits in a model](#where-a-timer-sits-in-a-model)<br>
   The three placements, and the one your application notices.
1. [A deadline out of the workflow aggregate](#a-deadline-out-of-the-workflow-aggregate)<br>
   Reading the time from an attribute instead of writing it into the model, and what a `java.time` value looks
   like once it is there.
1. [How exact the firing is](#how-exact-the-firing-is)<br>
   A timer says when it may fire at the earliest, and the rest is the engine's.
1. [Which time zone a timer counts in](#which-time-zone-a-timer-counts-in)<br>
   The question BPMN does not answer, and the shape of a value which survives a change of BPMS.

## The three forms a timer takes

A BPMN timer event carries exactly one of three attributes, and each of them is written as ISO-8601:

| Attribute | What it says | Example |
|---|---|---|
| `timeDate` | one point in time | `2026-12-24T09:00:00Z` |
| `timeDuration` | how long to wait from now | `PT3S`, `P14D` |
| `timeCycle` | a repeating interval | `R1/PT5S`, `R5/PT10S` |

The same text works on every BPMS, because the attribute is plain BPMN rather than a dialect. The blueprint
[`bpmn-timer`](https://github.com/vanillabp-blueprints/bpmn-timer-springboot) carries `PT3S` in its Camunda 7
model and in its Camunda 8 model, and the element is written the same way in both files. An engine may accept
more than these three, and what it accepts beyond BPMN is in the engine's own BPMN reference, which your
[adapter's *Configuration* page](BPMS-adapters) links.

No adapter checks whether that text is a valid date, duration or cycle. VanillaBP asks a start event whether it
carries a timer at all, because a workflow the BPMS starts on its own needs an aggregate, and beyond that the
value is the engine's to read. So a malformed one is the engine's error and shows up in the engine rather than
while your application boots. The one thing an adapter does look inside a timer for is an expression, see
[a deadline out of the workflow aggregate](#a-deadline-out-of-the-workflow-aggregate).

Two things BPMN does not settle either. How often a cycle runs when it names no repetition count, and what
happens to a date already in the past when the model is deployed. Both are the engine's answer rather than
VanillaBP's, so write the repetition count (`R1/`, `R5/`) where the number matters, and read your engine's
documentation for the other one.

## Where a timer sits in a model

A timer can sit in three places, and each of them means something else.

On a start event it makes the BPMS start a workflow on its own, once or on a cycle. Your application builds the
workflow aggregate before anything else of that process runs, in a `@WorkflowStartedByBpms` method. What that
looks like is [a workflow nobody started through VanillaBP](Starting-workflows#a-workflow-nobody-started-through-vanillabp).
Not every BPMS can do it: the
[comparison](Choosing-a-BPMS#what-differs) has the row, and the Process-Engine-API adapter refuses such a model
while deploying, because its API never reports a start the application did not ask for.

On a catch event in the sequence flow it is a plain wait. The workflow stops there and carries on when the timer
fires. Your application has nothing to do with it and hears nothing about it.

On the boundary of an activity it is a deadline or a reminder, depending on whether it interrupts. An
interrupting timer takes the activity away and the token leaves along the path behind the timer. A
non-interrupting one leaves the activity alone and starts a second path next to it.

Only the interrupting boundary event reaches your code, and only where the activity is a task your application
left open. Such a task is canceled, and a handler which declared `@TaskEvent CANCELED` is called once more so it
can drop the task id it kept. When that call arrives differs per BPMS, and a workflow which walks into another
timer right after the boundary event may hear it much later, see
[completing and canceling asynchronous tasks](Workflow-tasks#completing-and-canceling-asynchronous-tasks).
Answering a task which is gone is a no-op on every BPMS, so correctness never depends on that call arriving.

## A deadline out of the workflow aggregate

A literal in the model belongs to the process. Changing it is a new version of the process, with the workflows
which already started still running on the old one, and that is the right shape for a cooling-off period the
process itself defines. A deadline which belongs to a contract or to a customer is a different matter, and both
Camunda engines take an expression in place of the literal. The expression reads the shared values of your
workflow aggregate, so the attribute it names has to travel, see
[what is shared, and when](Workflow-aggregates#what-is-shared-and-when). Camunda 7 reads the three timer
attributes while your application starts for exactly this reason: it collects the expressions written in them
and reports the ones which navigate an attribute the BPMS never gets to see.

What arrives in the model is the text the Java type writes for itself, and ISO-8601 has more shapes than
`java.time` writes. Four points are worth knowing before a model reads such an attribute
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#57-the-way-back-reads-what-the-way-out-wrote-and-refuses-the-forms-which-do-not-carry-a-value):

- A `Duration` carries days down to seconds and a `Period` years down to days. Neither of them writes the
  combined `P3Y6M4DT12H30M5S`, so a span mixing months and hours has to be two attributes or a `String`.
- `java.time` writes a duration of a day or more in hours, so `Duration.ofDays(14)` reaches the model as `PT336H`.
  The timer fires at the same moment either way, because the engine reads both forms. What differs is the wording
  an operator reads in the engine.
- A cycle such as `R5/PT10S` is no `java.time` value at all. Share it as a `String`.
- A point in time travels as an `Instant`, an `OffsetDateTime` or a `ZonedDateTime`. A `java.util.Date` travels as
  the instant it holds, and a `java.util.Calendar` is the one type VanillaBP refuses to share: an aggregate with
  a shared one does not boot, and the message asks for an `Instant`
  [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#59-a-calendar-the-bpms-would-be-given-stops-the-boot).

## How exact the firing is

A timer says when it may fire at the earliest. How long it then takes until the workflow actually moves on is the
engine's business, and it is worth knowing before a process promises somebody a reaction within the minute.

Camunda 7 is the one with a number in these wikis. A job which is due later, a timer among them, waits for the
next acquisition cycle of the engine's job executor, which is five seconds widening to sixty while nothing
happens. The adapter can be told to wait for the due date instead, see
[a job due later waits for the next acquisition cycle](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#a-job-due-later-waits-for-the-next-acquisition-cycle).

On the other two the timer is scheduled by something VanillaBP does not run, a remote cluster for Camunda 8 and
whatever engine sits behind the Process-Engine-API. What each of them promises about the moment is in its own
documentation, and its adapter's *Deviations* page names what VanillaBP cannot make up for.

## Which time zone a timer counts in

BPMN does not say. The words time zone, UTC and daylight saving do not appear in the specification at all, and
a cycle meaning "every Monday at 9am" does not say whose nine o'clock that is. So the answer belongs to the
engine, and the engines do not agree. VanillaBP sets no zone and no clock on any of them, and it never reads the
date, the duration or the cycle, so there is nothing it could straighten out. Each adapter's *Deviations* page
says what its BPMS does with a value which names no zone.

What travels unchanged is a value which carries its own zone or offset. An `Instant` is shared as
`2026-12-24T08:00:00Z`, an `OffsetDateTime` as `2026-12-24T09:00:00+01:00` and a `ZonedDateTime` as
`2026-12-24T09:00:00+01:00[Europe/Berlin]`, and a `timeDate` reading one of those means the same moment wherever
the engine runs. A bare duration does not travel that way. Whether `P14D` is fourteen times twenty four hours or
fourteen calendar days is the engine's arithmetic, and the two differ by an hour whenever a daylight-saving
change falls in between.

So where the business rule is "in fourteen days at nine in the morning, local time", work that point in time out
in your application rather than in the model. Share it as an `Instant` or a `ZonedDateTime` and let the model
read it as a `timeDate`. Your code has the calendar of the customer, the engine has only the text.

A zone travels as a value of its own where you need one next to the point in time: a `java.time.ZoneId` and a
`java.util.TimeZone` both reach the BPMS as the id of the zone, `Europe/Berlin`. A `java.util.Calendar` does
not, and an aggregate sharing one does not boot
[(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#59-a-calendar-the-bpms-would-be-given-stops-the-boot).

Working days, public holidays and business hours are not part of a BPMN timer at all, so they belong in your
application for the same reason.
