A workflow module is ordinary Java plus a BPMN model, and most of it is tested the way the rest of your
application is tested. The short version: call your handler methods with a test double of `ProcessService`, boot
the module against an in-memory engine where a test needs VanillaBP itself, and keep a real BPMS for the tests
which have to prove that the process runs. The sections below take them in that order, cheapest first.

1. [A workflow service is ordinary code](#a-workflow-service-is-ordinary-code)<br>
   What a test double of `ProcessService` has to answer, and why a hand-written one keeps compiling.
1. [A workflow module without infrastructure](#a-workflow-module-without-infrastructure)<br>
   The in-memory engine of the Process-Engine-API adapter: what it answers for a test, and what it leaves to the
   test.
1. [A test against a real BPMS](#a-test-against-a-real-bpms)<br>
   What changes once an engine really runs the model, and the blueprints which do it.

## A workflow service is ordinary code

Nothing of VanillaBP has to run for this. A [`@WorkflowTask`](Workflow-tasks) method is a method of a bean of
yours: build a [workflow aggregate](Workflow-aggregates) in the test, call the method with it and assert what it
did to the aggregate. Loading and saving that aggregate around the call is VanillaBP's part, and it is exactly the
part a unit test does not need.

The other direction, the code which tells the process something, injects a `ProcessService`. That is a plain Java
interface, so a double is a class implementing it and no mocking framework is needed:

```java
class RideProcessServiceDouble implements ProcessService<Ride> {

  final List<Ride> started = new ArrayList<>();
  final List<String> correlated = new ArrayList<>();

  @Override public Ride startWorkflow(Ride ride) { started.add(ride); return ride; }
  @Override public Ride correlateMessage(Ride ride, String messageName) { correlated.add(messageName); return ride; }
  @Override public Ride correlateMessage(Ride ride, String messageName, String correlationId) { return correlateMessage(ride, messageName); }
  @Override public Ride completeTask(Ride ride, String taskId) { return ride; }
  @Override public Ride cancelTask(Ride ride, String taskId, String bpmnErrorCode) { return ride; }
  @Override public Ride completeUserTask(Ride ride, String taskId) { return ride; }
  @Override public Ride cancelUserTask(Ride ride, String taskId, String bpmnErrorCode) { return ride; }
  @Override public String getWorkflowModuleId() { return "taxi-ride"; }

}
```

Those eight methods are the whole obligation. Everything else the interface offers, a workflow started by message,
a pushed aggregate, a signal and the three methods a [viewer](Viewing-workflows) reads, is a `default` method, and
that is a promise rather than a convenience: what is added to `ProcessService` later is added as a `default`
method too, so the double you write today keeps compiling. The SPI holds itself to that with a class of its own,
`ProcessServiceTestDoubleCompileCheck`, which implements exactly the surface above; an abstract method added to
the interface breaks the compilation of the SPI's own build rather than yours.

Every one of them returns the aggregate it was given, which is what the real implementation does as well: the
persisted aggregate, attached where the persistence layer works that way.

## A workflow module without infrastructure

What a double cannot answer is whether the module holds together: whether every BPMN task has its method, whether
the module is found at all, whether the aggregate arrives where the model says it should. That needs VanillaBP and
an adapter, and the adapter with no infrastructure to bring is the
[Process-Engine-API adapter](https://github.com/vanillabp/process-engine-api-adapter/wiki). It talks to an
in-memory engine, `io.vanillabp.pea.mock.InMemoryProcessEngine`, unless you wire a real engine behind it, and that
engine is a bean of your test context which comes with the adapter dependency:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>process-engine-api-adapter-spring-boot</artifactId>
  <version>2.0.0</version>
  <scope>test</scope>
</dependency>
```

On Quarkus it is `process-engine-api-adapter-quarkus` next to `io.vanillabp:vanillabp-quarkus-integration`, both
of them extensions and therefore both named explicitly. The test scope fits the normal multi-module layout, where
the workflow module's own Maven module carries no adapter at all and the application module carries the one for
production; a module which is the application brings its own adapter along and then configures both, with
`vanillabp.prioritized-adapters` saying which of them a test starts workflows in.

Two settings are not optional: this adapter has no default for
[name clashes](Workflow-modules#how-name-clashes-are-avoided), so `name-clash-avoidance` has to say `use-prefix`
or `none`, and it counts as a remote BPMS, so the test application needs a
[phase-two outbox](Spring-Boot-integration#configure-the-transaction-outbox), which a JDBC or MongoDB test
database brings along by itself. Its own
[Getting started](https://github.com/vanillabp/process-engine-api-adapter/wiki#getting-started) writes the
configuration out.

What that buys is the whole VanillaBP side of your module. The application boots, which means the wiring between
your BPMN and your methods was validated and every startup message you rely on was written. The BPMN files of the
module are read and deployed, `startWorkflow` runs both of its phases, and the commands VanillaBP sends on behalf
of the workflow are recorded where the test can read them: `getStartedInstances()` names the workflows started,
`getInvocations()` every call in the order it was made, `getSubscriptions()` what the module subscribed to. The
engine can also be told to fail, with `failPreflightFor(bpmnProcessId)` for a phase one which refuses and
`failNextSyncFor(bpmnProcessId)` for a phase two which fails once, which is how a test reaches the rollback and
the retry paths without breaking anything else.

What it does not do is run your model. The engine holds the deployed resources as opaque bytes, so no token moves,
no gateway is evaluated and no timer fires. A task reaches your handler because the test hands it over,
`deliverTask(taskId, taskDefinition, bpmnProcessId, payload)` against the subscription of that task definition,
and handing the same one over twice is how the
[repeated delivery](Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again) is tested. So the order of
the steps in such a test is the test's script and not the model's, which is the line between this kind of test and
the next one: everything about your code is provable here, the model itself is not.

The adapter brings conditions of its own into such a test. The BPMN files are read from the location of the
adapter id you configure, so a module whose models live below `processes/camunda7` needs a `resources-location`
pointing at them (see [where VanillaBP looks for BPMN files](Workflow-modules#where-vanillabp-looks-for-bpmn-files)),
and the adapter reads a task's definition the way Camunda 8 models write it. And what the Process-Engine-API
cannot express is not answered here either, a workflow the engine starts by itself or the end of a workflow for
instance: its [deviations](https://github.com/vanillabp/process-engine-api-adapter/wiki/Deviations) are the list of
what a test on this engine cannot reach.

## A test against a real BPMS

Everything the model decides needs an engine which reads the model: gateways, timers, boundary events, the second
token of a parallel branch, the order in which your handlers are called. Such a test starts the workflow through
your own API and then waits for the workflow aggregate to say that the process got where it should.

The [blueprints](https://github.com/vanillabp-blueprints) are exactly that, one per aspect and one per platform,
and each of them ships the test as the proof of its aspect. Two rules of their test harness are worth taking over
whatever your project looks like. Assert on the workflow aggregate and never on the engine, because the aggregate
is the state of the business case and the only state which means the same on every BPMS, while a test reaching
into an engine's tables stops being a test of your application. And wait instead of asserting right away: a BPMS
runs its tasks in transactions of its own, and a remote one gets there eventually, so an assertion made
immediately after `startWorkflow` passes on an embedded engine and fails on a remote one. The harness polls a
fresh read of the aggregate until a condition holds, with a timeout generous enough that a slow machine does not
turn into a flaky test, and it says what was last seen when the timeout is reached.

What changes compared to the section above costs time rather than correctness. Infrastructure is the first part
of it: Camunda 7 is embedded, so a test on it needs the adapter and a database and nothing more, which makes it
the cheapest real engine to write tests against, while Camunda 8 is a cluster, a container or a real installation,
started once for the test run rather than once per test class.

The second part is the wait. A remote BPMS hands its tasks out through workers of its own, so the step your test
is waiting for happens once a worker got the job, and every wait is a wait for the aggregate rather than a sleep
of a fixed length. A cluster which answers reads from a model an exporter feeds also reports a workflow started
moments ago as unknown for a while. VanillaBP covers that where it knows which BPMS holds the workflow, by asking
again until the window has passed (Camunda 8: `workflow-visibility-timeout`, ten seconds by default, see
[right after the start](Viewing-workflows#right-after-the-start)), so a test which reads the history right after a
start pays that time instead of failing. A test which does not want to pay it asserts on the aggregate, which is
in your own database and lags behind nothing.

A test application is worth one more assertion, which the blueprints call their smoke test: booting proves that
every BPMN task has its method, and counting the `ProcessService` beans against the workflow modules on the
classpath proves that no module is missing. An application starts perfectly well without a module whose JAR was
left out of the dependencies, and nothing else notices.
