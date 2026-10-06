Built for the business processes of a normal company, fast or slow: a workflow may finish
within seconds or wait for weeks. What matters is not how quickly one workflow runs, but how
many operations all of them add up to, and VanillaBP is not built for thousands per second.
That choice is behind several design decisions you will meet in this wiki, the most visible
one being that VanillaBP asks the BPMS which engine holds a workflow rather than keeping a
register of its own. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#25-a-workflow-is-located-by-asking-not-by-a-registry)

An application which needs thousands of workflow operations per second has to be optimised
anyway, in places a framework cannot reach, and a project which needs it usually has the
budget to build what it needs. Where the cost of asking shows up first is a cluster of
application nodes, and the answer there is a
[shared election cache](Running-more-than-one-node#the-election-cache-is-per-node) rather than a different framework:
one node writes the association when the workflow starts and every other node reads it.

The models it deploys are BPMN, and the DMN decision tables their processes call. A `.dmn`
file next to the BPMN files of a workflow module is deployed with them, in the same
deployment. A module without an executable process deploys none of its decision tables,
because a decision travels with the processes calling it.
No annotation of the SPI addresses a decision: its result reaches your code as a process
variable like any other.
[Decision tables travel with the processes calling them](Workflow-modules#decision-tables-travel-with-the-processes-calling-them)
says how.

Authorization is not part of it. VanillaBP authorizes nothing and publishes no
endpoint of its own: `ProcessService` is a Java interface your code calls, its viewer
methods only read, and who may complete a user task or look at the history of a workflow
is decided where your application decides every other business operation. The one thing
which does serve HTTP is a module you add on purpose, the Camunda 7 adapter's
[Cockpit, Tasklist and Admin](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Cockpit-Tasklist-and-Admin),
and those are Camunda's own web applications with Camunda's own users and authorizations.
What VanillaBP does own is the connection an adapter opens to its BPMS: how credentials,
tokens and certificates are configured there is written out on the adapter's page, most
thoroughly for
[Camunda 8](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Configuration#proving-who-you-are).

That connection is also where "how big does this have to be" gets a number, and the number
belongs to the adapter rather than to this page: a remote engine is sized against the requests
an application keeps open to it, an engine running inside the application against the threads
and the database connections it takes there. Camunda 8 is the remote one, and its four numbers
are on
[Sizing](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/wiki/Sizing):
what one job worker costs, how many of them your models open, the connection pool they share
and how long a shutdown of them takes.

VanillaBP brings threads of its own for one thing only, and they belong on this page rather
than on an adapter's: the outbox dispatches what your transactions handed it on four threads
(`vanillabp.outbox.dispatch-threads`), each of which holds a connection to the database your
workflow aggregates live in while it works. Count them into that pool next to the handlers
which run at the same time. An application coming from version 1 had no such threads, and
what changes for it is written out under
[what the upgrade costs under load](Migrating-from-version-1#what-the-upgrade-costs-under-load).
