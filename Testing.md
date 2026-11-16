How do you test a workflow module? This page goes from the cheapest test to the most expensive one.
Most of it is about the middle part: an integration test which brings a real case to any point of
its process, on a real BPMS, through your own business code. The blueprint
[`module-process-driver`](https://github.com/vanillabp-blueprints/module-process-driver-springboot)
shows this pattern in full. This page explains it and links the blueprint for the details.

1. [A workflow service is ordinary code](#a-workflow-service-is-ordinary-code)<br>
   A unit test needs no engine.
1. [Bring a real case to any point of its process](#bring-a-real-case-to-any-point-of-its-process)<br>
   The process driver: the main part of this page.
1. [A read through your REST API sees an old aggregate](#a-read-through-your-rest-api-sees-an-old-aggregate)<br>
   The one trap the blueprint ran into.
1. [Without a cluster](#without-a-cluster)<br>
   A fast check of the wiring with the in-memory engine of the Process-Engine-API adapter.
1. [End to end with the user interface](#end-to-end-with-the-user-interface)<br>
   What changes when a browser and the Business Cockpit take part.
1. [Habits which keep the tests stable](#habits-which-keep-the-tests-stable)<br>
   A few rules which save you from tests that fail only sometimes.

## A workflow service is ordinary code

A workflow service is a class with `@WorkflowService`, and its `@WorkflowTask` methods are plain
Java methods. Your business code talks to the process through `ProcessService`, which is a plain
Java interface. So a unit test needs no engine and no Spring context:

- To test a task method, call it with a workflow aggregate and check what the method wrote into
  the aggregate or which system it called.
- To test code which starts a workflow or completes a task, give it a test double of
  `ProcessService`. Write it by hand or let a mocking library create it.

The methods your code calls on `ProcessService` return the workflow aggregate. A double does the
same: it returns the aggregate it got. A double written by hand has to implement
`startWorkflow`, the two `correlateMessage` methods, `completeUserTask`, `cancelUserTask`,
`completeTask`, `cancelTask` and `getWorkflowModuleId`. All other methods have a default which
throws `UnsupportedOperationException`. So if your code calls one of them, for example
`aggregateChanged` or `sendSignal`, your double has to override it as well.

A double written for an older version keeps compiling. Every method added to `ProcessService`
later is a `default` method, and the SPI holds this with a compile check of its own,
[`ProcessServiceTestDoubleCompileCheck`](https://github.com/vanillabp/spi-for-java/blob/main/src/test/java/io/vanillabp/spi/process/ProcessServiceTestDoubleCompileCheck.java).

A unit test says nothing about the BPMN model, the wiring of the tasks or the transactions. Keep
unit tests for edge cases of your business code, and test the rest with the next kind of test.

## Bring a real case to any point of its process

You want to test a user task in the middle of a process, in every situation which matters for the
business. To get there, each test has to play the whole history of the case first. If every test
does this on its own, the next change of the model breaks all of them.

A *process driver* puts that history into one place. It brings a real case to a named point of the
process, with your real code and a real BPMS, and the test starts there. The systems around your
application are played by a simulator, as the blueprint
[`module-simulator`](https://github.com/vanillabp-blueprints/module-simulator-springboot) shows. No
test jumps into the engine, and nothing inside the application is mocked.

### States and steps

The blueprint has a loan approval with two user tasks. From an amount of 10000 on, somebody has to
assess the risk first. Then the contract goes to an e-signature service, and somebody checks the
signed contract.

A `ProcessState` names a point where the workflow waits, together with its history:

| State | What is true there |
|---|---|
| `ASSESS_RISK_USER_TASK` | the task "Assess risk" is open |
| `CHECK_CONTRACT_USER_TASK_WITHOUT_SIGNATURE` | the task "Check contract" is open, and the signature has not come back yet |
| `CHECK_CONTRACT_USER_TASK` | the task "Check contract" is open, and the customer signed |

Two states can name the same task of the model with a different history. A state which ends in
`_USER_TASK` means that the task is open. The driver does not complete it. The test does that.

A *step* is a small class which does one thing: it prepares data in the simulator, triggers
something, or waits. Then it waits until the application shows the result. Two rules hold them together:

- a state names only the step which finishes it (`finishingSteps()`),
- a step names only the steps right before it (`prerequisites()` of the interface `Step`).

The driver follows these names back to the first step and runs the steps in that order. A step
which two others need runs only once. The whole way to a state is written down nowhere in one
piece. When the model gets one more task, the new step names the step before it, the step after it
names the new step, and nothing else changes: no other step, no state and no test. The driver
checks all states when it starts. A step without a bean, or two steps which need each other, stop
the application at once with a message which names them.

### Test data with defaults

`TestData` holds what a scenario says about the case. Every value has a default which makes sense
for the business. In the blueprint this is a customer with a good credit score who asks for a small
amount. A test changes only what its scenario is about. Here is a test from the blueprint, a little
shortened:

```java
public class CheckContractIT extends ScenarioTest {

  @Test
  public void aLargeLoanIsApprovedAfterItsRiskAssessment() {

    final var scenario = driver.advanceTo(
        ProcessState.CHECK_CONTRACT_USER_TASK,
        TestData
            .defaults()
            .withAmount(TestData.LARGE_AMOUNT));

    assertThat(loanApprovals.findById(scenario.getLoanRequestId()))
        .hasValueSatisfying(loanRequest -> assertThat(loanRequest.getRiskAssessed()).isTrue());
    checkTheContract(scenario);

  }

}
```

The test does not know about the task "Assess risk". The test data chose the branch of a large
amount, and a step on the way (`RiskAssessedOnTheWayStep`) completed that task. For a small amount
the same step does nothing. So a branch is chosen by the test data, and a step refuses test data
which can never lead to its state before it starts to wait.

### The driver never talks to the BPMS

The driver uses three things, and nothing else:

- the business code of the workflow module, the same code your API calls when a person clicks,
- the repository of the workflow aggregates, to see how far a case came,
- the test API of the simulator, to prepare data and to make a system act.

It does not move a token to an activity, and it does not ask the engine where a workflow is. It
does not even use `ProcessService`. Completing a task goes through your business code first,
because that code writes into the aggregate what the task means. A driver which skipped it would
test a case no user can make.

Why not let the engine jump to the task you want to test? Such a jump works only on one BPMS. And
it builds a state the real process never had: the data which the tasks before would have written
is missing, and the systems around the application never got their calls.

### Waiting

A BPMS moves a workflow on in its own time. VanillaBP gives the engine a command only after your
transaction has committed. So the driver waits, and it waits for the workflow aggregate, which
means the same on every BPMS. This only works if your business code writes a trace into the
aggregate at every point where the workflow waits: the id of each open user task, and a flag for
each answer of another system.

- **Wait for the wait point before you act.** A step completes a task only once the id of the task
  is in the aggregate. The id is there only when the task is open.
- **Wait until the state is stable before you return.** Completing a task returns before the engine
  moved on. So the last step of every state waits for something the workflow writes after the
  engine moved on, for example the id of the next task.
- **A timeout says why.** When the time runs out, the driver reads the aggregate as it was last
  seen and names the step and the reason in words of the business, for example "the workflow waits
  in the user task 'Assess risk'. Nobody completed it."

A message needs more care, because it needs no id and is easy to send too early. See
[a message which comes before the workflow waits for it](Message-correlation#a-message-which-comes-before-the-workflow-waits-for-it).

### One driver for tests, the dev shell and user interfaces

The driver lives in a Maven module of its own, `test-driver`, not in the workflow module. The
module which goes to production does not contain it. The tests of the workflow module live in
`test-driver` as well, because they need the driver and the driver needs the module. Maven does not
allow such a cycle between two modules, not even in the test scope.

The same driver also serves a running application through a small REST API:
`/process-driver/states` lists the states, and `/process-driver/advance-to` brings a new case to a
state and names its open task. The dev shell of the Business Cockpit and the tests of a user
interface use it. Two locks keep it out of production: the application takes `test-driver` only
with the Maven profile `test-driver`, and the driver adds no bean and no endpoint until
`process-driver.enabled` is `true`.

### A case at the press of a button in the dev shell

Somebody who works on a user interface, for example the form of a user task or the details of a
workflow, needs a case in the right state to look at. Clicking through the process takes minutes
each time, and the next change of the model changes the clicks. The process driver can do this
from the dev shell, the small page which plays the cockpit during development. The blueprint
[`cockpit-process-driver-frontend`](https://github.com/vanillabp-blueprints/blueprints/tree/main/blueprints-cockpit/cockpit-process-driver-frontend/react)
shows how. It is developed in the monorepo `blueprints`, and the link goes there because its own
read-only repository is not published yet.

The blueprint adds a page "Process driver" to the dev shell:

- The page asks the driver for its states (`/process-driver/states`). It has no list of its own,
  so a new state of the driver shows up there without a change in the frontend.
- A form takes the test data, and every field starts with a default. In the blueprint this is an
  amount large enough to reach every state and a good credit score. You change only what your
  case is about.
- One click sends the state and the test data to `/process-driver/advance-to`. The driver brings
  a real case to that state, through your business code and the simulator, the same way as in a
  test.
- The workflow module reports the case and its user task to the simulated cockpit after its
  transaction committed. So the page asks the cockpit again for a short while until it knows
  both. Then it links to the user task, which opens in its real form, and to the case.

The case is real, so the form shows what the module reported, and completing the task moves the
process on. A form tested against made-up data does not notice when the module changes what it
reports.

The page works only with the two locks above opened: the application built with the Maven profile
`test-driver` and started with `process-driver.enabled=true`. Otherwise every call of the driver
answers 404, and the page says which profile and which property switch the driver on.

The blueprint tests the page in a browser, without an application and without a cockpit. The
tests answer the calls of the driver and of the cockpit at the network level. If your cockpit
already has a dev shell of its own, add the page there instead of keeping a second one.

### The same test on every BPMS

The tests run against each BPMS of the build. The POM of `test-driver` has one Maven profile per
BPMS: `camunda7` (the default, embedded), `camunda8` (needs a running cluster), `operaton` and
`cibseven`. Not one line of Java changes between them:

```bash
mvn verify
mvn verify -Pcamunda8
```

Because the driver never talks to the BPMS, a test which passes on one engine and fails on another
shows a real difference between them, not a difference in the test.

## A read through your REST API sees an old aggregate

The blueprint ran into one trap. The driver waits by reading the aggregate again and again. In a
test this works. Through the REST API of the driver it did not: the driver never saw the progress
of the workflow.

The reason is `spring.jpa.open-in-view`. Spring Boot keeps one `EntityManager` open for the whole
HTTP request, and each transaction of that request uses it. Without clearing it, the
`EntityManager` answers every read from what it loaded before, and the writes of the BPMS stay
invisible.

The blueprint solves this in one class, `StepSupport`. Every read of the aggregate and every call
of the business code runs in a transaction of its own (`TransactionTemplate` with
`PROPAGATION_REQUIRES_NEW`), and that transaction first clears the `EntityManager`:

```java
ownTransaction.executeWithoutResult(status -> {
  entityManager.clear();
  call.run();
});
```

If your driver sees no progress only when it runs through its REST API, a read or a call bypasses
this and gets an answer from the cache of the request.

## Without a cluster

The [Process-Engine-API adapter](https://github.com/vanillabp/process-engine-api-adapter/wiki)
brings an in-memory engine, `io.vanillabp.pea.mock.InMemoryProcessEngine`. It comes with the
adapter itself: `io.vanillabp:process-engine-api-adapter-spring-boot` and
`io.vanillabp:process-engine-api-adapter-quarkus` depend on `io.vanillabp:process-engine-api-mock`.
As long as you provide no beans of your own for the Process-Engine-API interfaces, the adapter
talks to this engine (see
[which engine does it talk to](https://github.com/vanillabp/process-engine-api-adapter/wiki/Configuration#which-engine-does-it-talk-to)).

What it does: your application boots without any infrastructure, your workflow modules are
deployed, a workflow is started, and the engine records every call it gets. So it is a fast check
of the wiring: are the modules found, does the configuration pass the checks at startup, does a
start reach the engine.

What it does not do: it does not run your BPMN model. It cannot read tasks out of the deployed
files, so no task opens because a sequence flow led to it. A test hands a task to your handler
itself, with `deliverTask`, and then checks what the handler did. A test against this engine
proves nothing about your process or about the behavior of a real BPMS. Use it as a tool for a
quick check, not as the main form of your tests.

## End to end with the user interface

When a module has no user interface, the integration tests above already go through every
interface it has: its API, the cockpit and the systems around it. They are its end-to-end tests.
When the module has a user interface, the tests of that interface come on top.

The cockpit blueprints show the parts:
[`cockpit-user-task-frontend-react`](https://github.com/vanillabp-blueprints/cockpit-user-task-frontend-react)
(also as [Angular](https://github.com/vanillabp-blueprints/cockpit-user-task-frontend-angular) and
[Vue](https://github.com/vanillabp-blueprints/cockpit-user-task-frontend-vue)) tests its forms in a
browser with Playwright, through test ids which are the same in all three frontends.
[`cockpit-user-task-application`](https://github.com/vanillabp-blueprints/cockpit-user-task-application-springboot)
runs the Business Cockpit and its MongoDB with Docker Compose.

Two things change compared to the tests above.

The cockpit, its database and often a user directory run as containers next to your application.
They take time to start, and the test has to wait until they are ready.

And the cockpit does not learn about a user task at the moment the engine creates it. The report
is written into an outbox in the transaction of the workflow and sent after the commit (see
[the path a report takes](https://github.com/vanillabp/business-cockpit/wiki/Architecture#the-path-a-report-takes)).
So a task shows up in the list a little later, and after it was completed it is gone a little
later. A test which looks for the task has to allow for that time: it waits, with a limit, until
the task shows up or is gone. It never checks once and fails. The test `CheckContractIT` of
`module-process-driver` does this against the simulated cockpit. It waits until the cockpit got
the user task, and after the check it waits until the task ended.

To get a case into the right state for such a test, call the REST API of the process driver
instead of clicking through the whole process.

## Habits which keep the tests stable

- **Test against a real BPMS.** An embedded engine like Camunda 7, Operaton or CIB seven is cheap.
  Use it freely. A remote engine like Camunda 8 needs a cluster, for example from Testcontainers.
- **Share one application context.** Give all test classes the same configuration, as the base
  class `ScenarioTest` of the blueprint does. Then Spring starts the application once. A class
  which needs a configuration of its own gets `@DirtiesContext`. Otherwise Spring keeps its context,
  and its engine keeps working, until the JVM ends. The job executor of Camunda 7, for example,
  then keeps polling the database the next test classes use.
- **One workflow module id per test application.** VanillaBP finds `@WorkflowService` classes on
  the class path, and all tests of a Maven module share one class path. Two test applications with
  the same workflow module id register each other's workflow services.
- **Wait for the stored state, not for a signal on the way.** A listener which reports that
  something happened runs before the work is fully finished. Wait until the database shows the
  result.
- **Reset what you changed.** A test which changes a shared bean, for example the answer of a
  simulated system, resets it after itself. Otherwise the next test fails for no visible reason.
- **Do not make a test wait longer to make it pass.** Read the reason a timeout gives first. A
  longer wait hides the fault.
