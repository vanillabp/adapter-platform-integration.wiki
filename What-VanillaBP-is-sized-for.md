VanillaBP is built for the business processes of a normal company, fast or slow. A workflow may
finish within seconds or wait for weeks. What matters is not how fast one workflow runs. What
matters is how many operations all of them add up to, and VanillaBP is not built for thousands per
second. This choice is behind several design decisions you will meet in this wiki. The most visible
one: VanillaBP asks the BPMS (business process management system, the engine which runs your
processes) which engine holds a workflow. It does not keep a register of its own. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#5-what-the-election-remembered-is-a-hint-never-an-answer)

An application which needs thousands of workflow operations per second has to be optimised anyway.
That happens in places a framework cannot reach, and a project with such needs usually has the
budget to build what it needs. The cost of asking shows up first in a cluster of application
nodes. The answer there is a
[shared election cache](Running-more-than-one-node#the-election-cache-is-per-node), not a different framework:
one node writes the association when the workflow starts, and every other node reads it.

VanillaBP deploys BPMN models and the DMN decision tables their processes call. A `.dmn`
file next to the BPMN files of a workflow module is deployed with them, in the same
deployment. A module without an executable process deploys none of its decision tables,
because a decision travels with the processes which call it.
No annotation of the SPI (service provider interface, the API your code uses) addresses a
decision. Its result reaches your code as a process variable like any other.
[Decision tables travel with the processes calling them](Workflow-modules#decision-tables-travel-with-the-processes-calling-them)
says how.

Authorization is not part of VanillaBP. It authorizes nothing and publishes no endpoint of its
own. `ProcessService` is a Java interface your code calls, and its viewer methods only read. Who
may complete a user task or look at the history of a workflow is decided in the same place where
your application decides every other business operation. The one thing which does serve HTTP is a
module you add on purpose, the Camunda 7 adapter's
[Cockpit, Tasklist and Admin](https://github.com/vanillabp/camunda7-adapter/wiki/Cockpit-Tasklist-and-Admin).
These are Camunda's own web applications with Camunda's own users and authorizations.
What VanillaBP does own is the connection an adapter opens to its BPMS. The adapter's page says
how to configure credentials, tokens and certificates for it. The page for
[Camunda 8](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#proving-who-you-are)
covers this in the most detail.

This connection is also where the question "how big does this have to be" gets a number. That
number belongs to the adapter, not to this page. You size a remote engine by the requests an
application keeps open to it. You size an engine inside the application by the threads and the
database connections it takes there. Camunda 8 is the remote one, and its four numbers are on
[Sizing](https://github.com/vanillabp/camunda8-adapter/wiki/Sizing):
what one job worker costs, how many of them your models open, the connection pool they share
and how long it takes to shut them down.

VanillaBP has threads of its own for one thing only, so they belong on this page and not on an
adapter's page. The outbox sends on what your transactions handed to it, and it does so on four
threads (`vanillabp.outbox.dispatch-threads`). While it works, each of these threads holds a
connection to the database your workflow aggregates live in. Count them into that pool, next to
the handlers which run at the same time. An application coming from version 1 had no such
threads. What changes for it is described under
[what the upgrade costs under load](Migrating-from-version-1#what-the-upgrade-costs-under-load).

These threads, the handlers of your adapter and your own callers all draw from one connection pool.
[The pools of an application](The-pools-of-an-application) names every pool, says what depends on what and
which meter shows the one which runs out first.
