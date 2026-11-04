From 8.10 on, a Camunda 8 cluster can suspend a process instance, in Operate or over REST. While it is suspended,
the cluster refuses every answer to one of its tasks. This page says what your application sees then and what it
has to do.

The short version: a call of `completeTask`, `cancelTask` or `completeUserTask` on a task of a suspended workflow
throws `io.vanillabp.spi.process.WorkflowSuspendedException`. Your transaction rolls back and the task stays open.
Catch the exception where your user can be told, and make the same call again once somebody resumed the workflow.
An answer which was already on its way after your commit waits until the resume and then goes through. You do not
have to do anything for it.

1. [What your call sees](#what-your-call-sees)<br>
   The exception, the calls which throw it and what to do with it.
1. [An answer which was already on its way](#an-answer-which-was-already-on-its-way)<br>
   The outbox entry waits, uses no attempt, and goes through after the resume.
1. [A job a worker held when the workflow was suspended](#a-job-a-worker-held-when-the-workflow-was-suspended)<br>
   When the cluster hands it out again, and what that means for an asynchronous task.
1. [How the adapter finds out](#how-the-adapter-finds-out)<br>
   The refusal, the two questions after it, and the moment in which they read the old state.
1. [What an extension hears](#what-an-extension-hears)<br>
   The Business Cockpit and other extensions learn about the suspension at once.
1. [Release lines](#release-lines)<br>
   Why the lines 8.8 and 8.9 behave as before.

## What your call sees

| You call | On a task of a suspended workflow |
|---|---|
| `completeTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `cancelTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `completeUserTask` | throws `WorkflowSuspendedException`, your transaction rolls back |
| `cancelUserTask` | refused on every line anyway, see [Deviations](Deviations#cancelusertask-is-not-supported) |

The exception is part of the VanillaBP SPI, not of the Camunda client. Every adapter of a BPMS which can suspend a
workflow throws the same type, so code which catches it keeps working after a move to another BPMS. Its cause is
the refusal of the cluster, for the log.

The message names the task and the adapter id, and it says what to do: resume the workflow, for example in
Operate, and then call again. The adapter does not wait for the resume inside your call. A suspension is ended by
a person, and your transaction cannot wait for one.

A workflow started by a call activity is not suspended with its caller. Its tasks can be answered as usual.

## An answer which was already on its way

VanillaBP answers a task in two steps: the check above runs inside your transaction, and the command to the cluster
runs after your commit, through the
[phase-two outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).
If somebody suspends the workflow between the two, the cluster refuses the command.

The outbox entry then waits. It asks again every 30 seconds, for as long as the workflow is suspended, and none of
these attempts counts against its retries. Once the workflow is resumed, the next attempt goes through. So the
answer is at most 30 seconds late after the resume.

The wait has no time limit. `vanillabp.outbox.wait-for-visibility-at-most` does not block such an entry, even over a
weekend. If the workflow is canceled while it is suspended, the wait ends as well: the next attempt finds the task
gone, as it would for any task which ended before its answer came.

A user task can end up here even when nobody suspends it after your commit. See
[the moment the read model is behind](#the-moment-the-read-model-is-behind).

## A job a worker held when the workflow was suspended

A job which a worker had fetched before the suspension stays locked to that worker. The cluster does not hand it
out again at the resume. It comes back when its lock ends. If the lock ended during the suspension, it comes back
right at the resume. This was measured against `camunda/camunda:8.10.7` on 2026-11-01. The Camunda documentation
says such a job is reactivated on resume, which those runs did not show.

What that means for you:

- **An asynchronous task** keeps its lock for [`async-task-lock-renewal`](Configuration#timeouts-and-worker-settings),
  one hour by default. That does not delay it by an hour. Your application answers it with `completeTask` or
  `cancelTask`, the outbox sends the answer by the job's key, and the cluster accepts it after the resume. The
  answer is at most one wait of 30 seconds late.
- **A synchronous `@WorkflowTask` method** whose completion the cluster refused waits for the rest of its
  [`job-timeout`](Configuration#timeouts-and-worker-settings), five minutes by default. Then the job comes back, and
  VanillaBP answers it with the outcome it recorded, without calling your method again.

The adapter does not give the lock back early. While the workflow is suspended the cluster refuses that too, and
the adapter is not told when the workflow is resumed. A short `job-timeout` keeps the delay short, and you want one
anyway, because it is also the time a crashed handler needs to be delivered again.

## How the adapter finds out

The cluster refuses a command about a task of a suspended workflow with HTTP `409` and the title `INVALID_STATE`,
on gRPC with `FAILED_PRECONDITION`. It uses the same code for a user task which is still being created, for a job
which another worker holds and for a task the cluster is ending. So the code alone does not say why.

After such a refusal, and only then, the adapter asks two questions. The first one finds the process instance of the
task: the job search for a service task, the user-task lookup for a user task. The second one reads the state of
that instance. If it is `SUSPENDED`, the refusal was a suspension. A call on an active workflow costs nothing extra.
[Cluster APIs](Cluster-APIs#what-goes-through-the-search-api) lists the calls.

The check of a service task also decides which adapter holds the task, where a workflow module is
[migrated between two BPMS](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration). A task of
a suspended workflow counts as held by this cluster. So the call reaches this adapter, and the exception above tells
you why it cannot be answered now.

### The moment the read model is behind

Both questions go to the search API, which runs behind the engine. It showed the suspension 129 to 530 ms after the
command, in the same measurement. A call in that moment reads the workflow as active and behaves as it did before:

- a service task: the raw refusal of the cluster reaches your call, and your transaction rolls back;
- a user task: the refusal is read as a task which is still being created, so your transaction commits, and the
  answer [waits in the outbox](#an-answer-which-was-already-on-its-way) until the resume.

Either way nothing is lost. The adapter accepts this window rather than asking the engine on every call.

## What an extension hears

Each time the adapter finds a suspension, it tells the extensions of VanillaBP, for example the
Business Cockpit. It does so just before your call gets the exception, and just before the outbox
entry waits, on every attempt. The extension gets the adapter id, the workflow module, the process,
the aggregate id, the process instance key and the task. So the cockpit can show the workflow as
suspended at once, and does not have to wait for its own check.

Your application sees nothing of this. Whatever an extension does with the news, your call gets
the same exception. The worker of a synchronous `@WorkflowTask` method does not report a suspension,
because it does not ask why the cluster refused its completion. See
[Extensions](https://github.com/vanillabp/adapter-platform-integration/wiki/Extensions) for what an
extension author gets.

## Release lines

Only clusters of 8.10 and later can suspend a process instance. On the lines 8.8 and 8.9 the adapter asks nothing,
and their clients do not know the state. An application on one of those lines against an 8.10 cluster behaves as
before: see [Which release line to use](Home#which-release-line-to-use).
