# Workflow tasks on Camunda 8

The generic contract of a `@WorkflowTask` method (aggregate loaded, method invoked, aggregate saved; `TaskException`
= BPMN error with committed changes; any other exception = rollback and retry) is described in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks). This page adds
what Camunda 8 does with it.

## Wiring in the BPMN

The task definition is the **`zeebe:taskDefinition` type** of the service task (also send, business-rule and
script tasks). Set *Task definition → Type* in the modeler to the `@WorkflowTask` method's task definition, which
defaults to the method name.

Task wiring is validated at deployment: every BPMN task needs a matching `@WorkflowTask` method, and unwired
`@WorkflowTask` methods are reported per module (classes whose processes are served by another adapter are not
reported, which is the migration policy).

## Delivery and execution model

`@WorkflowTask` methods are served by **polling job workers**: one worker per distinct task definition found in
the workflow module's BPMN files, opened when workflow processing starts.

Deliveries are **at least once**, so write handlers idempotently. Per delivered job:

1. a NEW local transaction is opened and the aggregate loaded by its ID variable,
1. the `@WorkflowTask` method is invoked,
1. the aggregate is saved and the transaction **commits**,
1. only then the outcome is reported to the cluster:
   - normal return → *complete job*; a `NOT_FOUND` answer is tolerated with a WARN (the job was already completed
     by an earlier delivery, the documented at-least-once residual);
   - `TaskException` → *throw error* with the error code (a BPMN error, and the aggregate changes stay COMMITTED,
     as in Version 1);
   - any other exception → the local transaction is rolled back and the job is failed with decremented retries.
     Camunda 8 redelivers until retries are exhausted, then raises an incident.

## Job timeouts

`job-timeout` (default `PT5M`) is how long a delivered job stays locked for the worker. Choose it **longer than
the handler's worst-case runtime**, because a too-short timeout causes duplicate invocations. It can be configured
per adapter, workflow module, workflow and task, see [Configuration](Configuration#timeouts).

**Limitation:** workers subscribe by job type only. If the SAME task definition appears with DIFFERENT resolved
job timeouts within one module, the startup fails with a guiding message. Give the definitions distinct names or
align the timeouts.

## Asynchronous tasks (`@TaskId`)

A handler receiving the task ID (the job key) leaves the task open and completes it later via
`ProcessService#completeTask`. Such a job must not be redelivered while it waits, so after the commit the adapter
extends its lock ONCE to the `async-task-timeout` (default `P14D`). The worker's own `job-timeout` stays SHORT,
because it is the crash-recovery horizon for synchronous handlers. Complete the task within the
`async-task-timeout` horizon, or it is redelivered (idempotency applies).

`ProcessService#completeTask` / `#cancelTask`:

- the job is located by its key (the `@TaskId` value);
- the awareness probe and the phase-one check are the same NON-ADVANCING command, a lock refresh to the
  `async-task-timeout`: success means the job exists, `NOT_FOUND` maps to "unknown", a connection failure to
  "BPMS unavailable" (VanillaBP never falls back to another adapter then);
- the phase-one check runs as late as possible, as a pre-commit transaction synchronization, which minimizes the
  window between check and dispatch;
- phase two, after your commit and through the outbox, sends *complete job* respectively *throw error* (the BPMN
  error code routes boundary events). A `NOT_FOUND` answer is tolerated with a WARN.

**`@TaskEvent CANCELED` cannot be delivered for service tasks**, because Zeebe does not notify workers about
canceled jobs.

## User tasks

Camunda-managed user tasks (`zeebe:userTask`) carry an **EXTERNAL form reference**, and that reference IS the task
definition (the Version-1 convention).

At deployment the adapter adds the Version-1-compatible lifecycle task listeners to the BPMN model: per user task
a `creating` listener (→ `@TaskEvent CREATED`) and a `canceling` listener (→ `CANCELED`), of type
`io.vanillabp.userTask:<external form reference>` with `retries="0"`. The `creating` listener is inserted FIRST
and the `canceling` listener LAST, so modeller-defined listeners stay in between. **Upgrading a Version-1
application produces a byte-identical BPMN and therefore no new process version.**

- Listener jobs are consumed like normal jobs (one worker per listener job type), are ALWAYS completed, and
  deliver the **user-task key** as `@TaskId`. A failing notification fails the listener job (retries 0 →
  incident).
- The notification handler is OPTIONAL.
- `completeUserTask` completes by the user-task key after your commit. Phase one re-checks existence pre-commit
  via an empty user-task update carrying only an audit `action`, which is also the awareness probe. *Note:*
  modeller-defined `updating` listeners would fire on such probes.
- **`cancelUserTask` is NOT supported on Camunda 8.8.** The engine offers no command to cancel a Camunda-managed
  user task by BPMN error (*throw error* is job-based), and Version 1's marker-variable workaround is broken by
  Version 1's own admission. A guiding error explains it. Support is expected with the Camunda 8.10 listener
  capabilities.

## Versions of a process

Camunda 8 counts a process definition's version upwards per BPMN process id, and every activated job carries the
version of the definition its instance runs on. The adapter reports it with every task, user-task listener job,
BPMS-initiated start and workflow end, so a
[`version` made of numbers](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#versions-of-a-process)
works against any cluster, without a query.

A boundary naming the model's `zeebe:versionTag` is a different matter: a job never carries the tag, so the adapter
has to ask the cluster which version carries which tag. That is a query-API search
(`newProcessDefinitionSearchRequest`), which needs a cluster **with secondary storage**. Without it the adapter says
so once and version specifications naming a tag match nothing, while specifications made of numbers keep working.

The queries are few by design: one per process while the application starts (after the deployment) and one for a
version the application never deployed itself, which is what a rolling deployment produces while another node is
already ahead. The version of the model deployed by this very start needs no query: the deploy command reports it,
and the tag is read from the model.

## Sharing workflow-aggregate data

This adapter talks to a **remote** cluster: a FEEL expression can only see what VanillaBP pushed as a process variable. The default of this adapter is therefore **everything is shared**, unless you exclude it with `@NoSyncWithBPMS` (see [workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)).

The shared attributes are pushed as process variables whenever the adapter talks to the cluster on behalf of a workflow: starting a workflow (also by message), **completing a job at the end of a `@WorkflowTask` method** (a `TaskException` becoming a BPMN error included), completing or canceling an asynchronous task, completing a user task and correlating a message. All shared values travel every time.

The push at the end of a `@WorkflowTask` is what makes a **gateway directly behind a service task** work: it evaluates the values that method produced. The values are read AFTER the method's local transaction committed (the aggregate is loaded in an own transaction), which keeps the at-least-once order of the worker untouched. If that read fails, the job is still completed, with the aggregate-ID variable only and a warning naming the workflow.

**User-task lifecycle listener jobs push nothing.** They only gate a transition of a user task that stays in the cluster: after `creating` nothing downstream is evaluated yet, and `canceling` means the task is being removed. The aggregate state reaches the cluster at the next real sync point, the completion of that user task.

Independent of the annotations, the **workflow aggregate's ID is always written** as a process variable named after the aggregate's ID attribute. Camunda 8 has no business key, so that variable is how VanillaBP finds the workflow again. Message correlation keeps its rule as well: no message CONTENT travels, only the aggregate state.

