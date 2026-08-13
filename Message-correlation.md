# Message correlation on Camunda 8

The API and its rules (aggregate = source of truth, no payload travels to the BPMS, call within a transaction) are
described in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation). This page
adds what Camunda 8 does with it.

## Subscription injection: nothing to model

Camunda 8 correlates messages by a **correlation key** which the model has to point at via a
`zeebe:subscription` expression. VanillaBP's technical correlation key is the workflow aggregate's ID, so at
deployment the adapter **injects** the correlation-key expression `=<aggregate-ID variable>` into every message
subscription lacking one:

- message catch events (intermediate catch events, boundary events, receive tasks) work **without manual model
  tweaks**;
- an expression you modelled yourself stays untouched, so Version-1 models deploy unchanged.

## Correlating

`correlateMessage(aggregate, messageName)` publishes the message AFTER your commit (through the phase-two outbox)
with `correlationKey = aggregate ID` and **no variables**. Camunda 8 buffers published
messages for the message TTL, so correlating slightly *before* the instance reaches the catch event is fine.

`correlateMessage(aggregate, messageName, correlationId)` uses the correlation id AS the message's correlation
key. In that case the model's `zeebe:subscription` must reference the variable holding that id, because the
injected default targets the aggregate ID. Model the expression explicitly where correlation ids are used.

## Starting a workflow by message

`startWorkflowByMessage(aggregate, messageName)` publishes with an empty correlation key, the start's idempotency
key as the message id and ONLY the aggregate-ID variable.

## Idempotency

- **With a correlation id:** the outbox idempotency key doubles as the Zeebe *message id*, so redelivered
  dispatches are rejected engine-side **within the message TTL** (engine default). A redelivery after the TTL
  could correlate again, which is the documented uniqueness window.
- **Without one:** deduplication is absent on purpose, since the same message may legitimately arrive several
  times over a workflow's lifetime.

## Awareness (BPMS election)

`awarenessOfWorkflow`, the probe deciding which BPMS holds a workflow in a
[migration setup](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration), searches process
instances by the variable carrying the workflow aggregate's ID. The same search carries `completeTask`,
`cancelTask`, the user-task operations, message correlation, `aggregateChanged` and the viewer.

A cluster stores variables as JSON and compares against that JSON, so the ID travels quoted - VanillaBP writes it as
a string whatever type your aggregate's ID attribute has. Nothing to configure, but worth knowing when you run such
a search yourself: `{"name":"id","value":"\"4711\""}` finds the instance, `"4711"` without the quotes finds
nothing.

**Without secondary storage the adapter answers optimistically** (with a one-time guiding WARN), because the query
API is unavailable then. That is the fallback, not the normal case: it is fine for single-BPMS setups, and for
migration scenarios (or for `aggregateChanged`) configure secondary storage for the cluster.

The query API is eventually consistent, which the probe inherits: a workflow started moments ago may not be
searchable yet, and an operation on it then fails with `WorkflowNotFoundException` although the workflow is
running. Operations following a start within the same second are the case to watch.

## Pushing a changed aggregate

`ProcessService#aggregateChanged(aggregate)` sends `SetVariables` for the process
instance. `aggregateChanged(aggregate, taskId)` sends it with `local(true)` for the element
instance of the scope that task RUNS in - the process, an embedded subprocess, or the one
iteration of a multi-instance embedded subprocess. Not for the task's own element instance:
in Camunda 8 every element instance is a variable scope, and the one belonging to a task
disappears with the task, so nothing would ever read what was written there.

Both happen AFTER the local transaction was committed, through the outbox, like every other
operation of this adapter. What travels is the aggregate's shared state plus the technical
aggregate-ID variable, read when the push is dispatched.

**It needs secondary storage.** Camunda 8 has no business key, and `SetVariables` takes a
process-instance or element-instance key - so the query API is the only way from an
aggregate's ID to those keys (the task id VanillaBP reports is the job's key, and a job
knows its element instance). Finding the scope AROUND a task takes a few queries more: the
API reports the children of a scope but never the parent of one, so the adapter walks down
from the process instance until the task's element instance shows up. On a cluster without secondary storage the adapter fails with
a guiding message instead of pretending the push happened; a task completion still pushes
the shared values, so modelling a task the workflow waits at is the way out there.

**Conditional events do not exist in Camunda 8.** The push is still useful for the same
reason a task completion is: the cluster can only evaluate expressions against variables
it was given, so a gateway behind the current element sees what was pushed.

The query API is eventually consistent: a workflow started or a task activated a moment
ago may not be findable yet. The push then reports what it could not find and the outbox
retries - which is why the operation carries no idempotency key at all.
