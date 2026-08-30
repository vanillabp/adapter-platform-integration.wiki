Business processes whose steps are minutes and days apart: an application which implements
such a process in high quality, at a price a normal project can afford. That is the trade
behind several design decisions you will meet in this wiki, the most visible one being that
VanillaBP asks the BPMS which engine holds a workflow rather than keeping a register of its
own. [(why)](https://github.com/vanillabp/adapter-platform-integration/blob/main/DECISIONS.md#25-a-workflow-is-located-by-asking-not-by-a-registry)

It is deliberately not built for a stream of thousands of workflow operations per second. An
application of that shape has to be optimised anyway, in places a framework cannot reach, and
a project which needs it usually has the budget to build what it needs. Where the cost of
asking shows up first is a cluster of application nodes, and the answer there is a
[shared election cache](BPMS-migration#the-election-cache) rather than a different framework:
one node writes the association when the workflow starts and every other node reads it.
