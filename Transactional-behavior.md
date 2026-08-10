# Transactional behavior

Camunda 8 is a **remote, eventually consistent** engine which cannot join the application's local database
transaction. The adapter therefore reports `needsTwoPhaseCommitForStartingWorkflows() == true` and every operation
against the cluster runs through VanillaBP's two-phase path plus the
[phase-two outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).

## Starting a workflow

- **Phase one** runs inside your transaction and only **validates** (resolves the aggregate ID, verifies the
  client is configured). It never contacts the cluster, because a remote call here would reintroduce ghost
  workflows on rollback.
- **Phase two** runs after your commit (through the outbox) and creates the process instance of the latest
  version with a **single process variable holding the workflow aggregate's ID** (as a string). The variable is
  named after the aggregate's ID property (`AggregatePersistenceAware.getAggregateIdName()`). No other variables
  are set, since synchronizing aggregate attributes is what `@SyncWithBPMS` is for.

So a rollback takes the start with it, and a commit guarantees the workflow is started eventually.

## Idempotency limitation

The phase-two outbox has **at-least-once** semantics. The duplicate-start window is *minimized* by several layers:

- the outbox entry's unique idempotency key (one entry per workflow module, BPMN process and aggregate),
- the DONE-retention of dispatched entries, and
- a probe before every RE-dispatched start: an entry dispatched before checks via the process-instance search
  whether the workflow already exists, and if so, the entry is consumed without creating a second instance.

A **residual window remains and is accepted** as an eventual-consistency property: after a hard crash between a
successful instance creation and recording the dispatch, the retry's probe may not see the instance yet (query-API
lag), and without secondary storage the probe cannot run at all. It then answers "unknown" and the idempotent
start proceeds. That is on purpose NOT the optimistic "active" of the election probe, which would skip and thereby
LOSE workflows. **Do not build on exactly-once semantics.**

## Completing tasks and correlating messages

The same two-phase shape applies: phase one performs a non-advancing existence check as late as possible
(pre-commit), phase two sends the actual command after your commit through the outbox. Details on
[Workflow tasks](Workflow-tasks) and [Message correlation](Message-correlation).

Handlers of `@WorkflowTask` methods commit their local transaction BEFORE the job is completed, which is why
deliveries are at-least-once and handlers have to be idempotent.

## Awareness probes (BPMS election)

In a [migration setup](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) VanillaBP
asks each adapter whether it knows a workflow or task:

| Probe | Mechanism | Notes |
|---|---|---|
| task | non-advancing job lock refresh | `NOT_FOUND` → unknown; connection failure → BPMS unavailable |
| user task | empty user-task update carrying only an audit `action` | modeller-defined `updating` listeners fire |
| workflow | process-instance search (query API) | **optimistic without secondary storage**, so configure it for migrations |
