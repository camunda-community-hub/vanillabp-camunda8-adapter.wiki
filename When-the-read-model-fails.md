A Camunda 8 cluster keeps two copies of what it knows. The engine holds the running state and works on it. An
exporter copies every change into the secondary storage, and the search API reads that copy. This page calls the
copy the read model. It is about the two ways the read model can fail while your application runs, what you see
then, what you do and what you leave alone.

The short version: the engine keeps working through both, and so does every service task, user task, timer and
start. What suffers are the operations which have to find a workflow first. Most of them come back on their own.
Two cases do not yet, and the list at the end of this page names them.

1. [What needs the read model and what does not](#what-needs-the-read-model-and-what-does-not)<br>
   Which of your calls search, and which only talk to the engine.
1. [When the secondary storage is down](#when-the-secondary-storage-is-down)<br>
   The storage refuses or does not answer. What you see and what comes back.
1. [When the exporter stands still](#when-the-exporter-stands-still)<br>
   The storage answers, but with an old state. The harder of the two.
1. [Starting or restarting a pod during the outage](#starting-or-restarting-a-pod-during-the-outage)<br>
   It starts, and what it misses.
1. [What to do and what to leave alone](#what-to-do-and-what-to-leave-alone)<br>
   The short checklist for whoever is on call.
1. [What does not recover on its own yet](#what-does-not-recover-on-its-own-yet)<br>
   The known gaps, and the work which closes them.

## What needs the read model and what does not

The engine does not need the read model. Your job workers fetch work from the engine, the cluster creates and
completes jobs, user tasks, timers and messages without it, and the adapter's checks of a single task are engine
commands as well. So these keep running whatever happens to the storage:

- starting a workflow, from your code or from a timer or message start event;
- every `@WorkflowTask` method, including the notifications of a user task;
- the `@WorkflowEnded` method;
- `completeTask`, `cancelTask` and `completeUserTask`.

What needs the read model is finding a workflow by its aggregate. Camunda 8 has no command which answers "which
process instance carries this aggregate". But VanillaBP writes down the process instance key when your application
starts a workflow, and for those workflows it asks the engine by that key instead of searching. So these do not
need the read model either, for a workflow your application started:

- `correlateMessage`;
- `aggregateChanged` without a task id;
- `aggregateChanged` with the id of a task which runs directly in its process, where the task is a user task or a
  service task your method left open. VanillaBP wrote down the process instance of that task when it handed you the
  task.

A workflow which version 1 started has no such key written down. The first `aggregateChanged` without a task id
searches for it, and VanillaBP then writes down the key the search found. From then on, everything above holds for
that workflow as well. The search happens once per workflow, and it needs the read model.

VanillaBP still searches before:

- `aggregateChanged` with a task id, where the task runs in a subprocess, to find the scope it runs in;
- `correlateMessage` and `aggregateChanged` on a cluster which several adapter ids of your application share, see
  [Cluster APIs](Cluster-APIs). There a key does not say which adapter id the workflow belongs to;
- the viewer and history API, and the question an extension such as the Business Cockpit asks about where a
  workflow lives.

The full list of calls is on [Cluster APIs](Cluster-APIs#what-goes-through-the-search-api).

## When the secondary storage is down

Measured against `camunda/camunda:8.10.0` with its storage in PostgreSQL, under load, for twelve minutes, once
with the database stopped and once with it frozen.

**What you see.** A search takes the whole `request-timeout` (ten seconds by default) and then fails, in both
cases: the cluster does not answer a search quickly when its database is gone. The cluster's health shows the
component `rdbmsStatus` as `DOWN`, while readiness and liveness stay `UP`, so an orchestrator does not restart the
cluster for it. Your log shows `could not determine awareness of the workflow of aggregate ... reporting
BPMS_UNAVAILABLE`.

**What your code sees.** Where `correlateMessage` and `aggregateChanged` still search (see the first section), they
throw an `IllegalStateException` saying the BPMS is unavailable, after those ten seconds. Your transaction rolls
back and nothing was planned. Your code, or whoever called it, repeats the call later. While it waits, the call
holds its database connection for those ten seconds, so a burst of such calls can empty your connection pool. That
comes back by itself when the storage does.

**What comes back on its own.** Everything that was already planned. An outbox entry which needs a search is
repeated at the growing intervals of the outbox and goes through once the storage answers. Twelve minutes cost at
most six attempts of the fifty an entry has, and no entry was blocked. After the storage was back, the exporter
caught up within a minute, and every workflow of the run ended exactly once: no lost task, message or push, no
task run twice, no incident.

## When the exporter stands still

Measured with exporting paused through the cluster's management API (`POST /actuator/exporting/pause`) for twelve
minutes, under load. The engine kept working and the storage kept answering, from the moment the exporter stopped.

**What you see.** Nothing fails loudly. The search answers, and it answers wrong in two ways: a workflow started
after the exporter stopped is unknown, and one which ended since then still looks active. Your log shows

```
Phase two (AGGREGATE_CHANGED) ... cannot run yet - the outbox entry '...' is dispatched again in PT10S (12 of 50 attempts used)
```

once for every planned call which still searches and whose workflow is newer than the exporter's last write. That
line is your alarm. The cluster's own health stays `UP` throughout.

**What your code sees.** `correlateMessage` and `aggregateChanged` are accepted for a workflow your application
started, on every node, also after a restart. VanillaBP reads the row it wrote when the workflow started, which
names the adapter and the process instance key, and asks the engine by that key. The engine answers in
milliseconds, so the call does not wait for the read model in your transaction. The message and a push without a
task id are delivered while the exporter still stands. The test `Camunda8AnOperationWithoutTheReadModelIT` holds
this: it pauses the exporter, makes the node forget what it remembered about the workflow, and both calls arrive.

On a cluster which several adapter ids share, VanillaBP searches instead of asking by key. The row still tells it
that the workflow exists, so the call is planned and repeated until the exporter has caught up, and it is not
dropped. Only a workflow without such a row, one VanillaBP did not see start, still gets a
`WorkflowNotFoundException` on a node which knows nothing about it. Repeating the call once the exporter has caught
up works.

**A push into the scope of a task.** `aggregateChanged(aggregate, taskId)` writes into the scope the task runs in.
For a task directly in its process that is the process instance, and the push is written while the exporter still
stands. For a task in a subprocess the adapter has to find the scope, and the read model does not know a task
created after the exporter stopped. For a task your application holds open, a user task or a service task your
method left open, the adapter then asks the engine whether the task is still there. If it is, the push is planned
again, and your log shows

```
the cluster still holds task '...' of aggregate '...', but its query API does not report the scope the task runs \ 
in. The push of the changed aggregate is repeated.
```

as part of the `cannot run yet` line above. Once the exporter has caught up, the value lands in the scope of the
task. Only a task the engine no longer holds is skipped, with `task '...' of aggregate '...' is completed -
skipping the push`. The engine is not asked about any other task, because the question sets the lock of a job
your method may be working on to the renewal window, counted from now, and that may be shorter than what is left of
it. Such a push is planned again until the read model knows the task, and the line
says `The engine is not asked`. If that line does not stop after the exporter caught up, check the task id your
application passed. Measured with the exporter paused for five minutes: 20 workflows reached their task during the
pause, and all 20 pushes arrived after it.

**What comes back on its own, and what does not.** Planned entries are asked again every ten seconds, the
`workflow-visibility-timeout`. Each of those counts as one attempt, so an entry gives up after about eight minutes
and is blocked. In the measurement the first entry was blocked eight minutes and eleven seconds after the exporter
stopped, and 153 entries ended that way. A blocked entry does not come back when the exporter resumes. It is the
first gap listed below.

## Starting or restarting a pod during the outage

A pod starts during both outages. With the storage down the start takes about thirty seconds longer, because the
adapter asks which versions of your processes the cluster holds, waits its `request-timeout` for that, logs

```
Could not determine the deployed versions of BPMN process '...' ... version specifications naming a version tag do not match until the next attempt
```

and goes on. Deploying, opening workers and delivering tasks need only the engine. Two things are missing on such a
pod until its next start: the report about the older versions the cluster holds, and the count of open user tasks
nobody serves. A version tag in `@WorkflowTask(version = ...)` is looked up again the first time a task asks for
it.

A restart no longer costs planned work. VanillaBP used to rely only on its memory of which workflows it started.
That memory told "the search does not know it" from "the search does not know it yet", and a new pod does not
have it. In the measurement of the older version, every planned `aggregateChanged` waiting at that moment, 480
entries, was taken for a workflow that no longer exists and dropped with

```
Skipped phase two of pushing the changed aggregate ... no configured BPMS knows it any more (a stale outbox entry ...); the entry is consumed
```

Now VanillaBP reads the row it wrote when the workflow started, which survives a restart, and asks the engine by
the process instance key in it. A restart during a storage outage did no harm in either version, because there the
search fails instead of answering "unknown".

## What to do and what to leave alone

- **Watch the exporter, not only the storage.** A stopped exporter does not show up as an error anywhere in the
  cluster. In your application it shows up as `cannot run yet` lines with a growing attempt count, and as
  `vanillabp.outbox.pending` rising. Alert on `vanillabp.outbox.blocked` as well.
- **Restarting your application pods is harmless** in both outages, for the workflows your application started
  (see above).
- **Repeat what failed.** `correlateMessage` and `aggregateChanged` which threw during the outage were never
  planned. Repeat them once the read model is back. A `WorkflowNotFoundException` during a stopped exporter does
  not mean the workflow is gone.
- **Do not raise `workflow-visibility-timeout` to bridge an outage.** It is the time VanillaBP waits for a normal
  export, and inside a transaction. A longer value only makes every call wait longer.
- **Raise `vanillabp.outbox.block-after-attempts` before planned maintenance of the exporter.** At ten seconds an
  attempt, fifty attempts last eight minutes. 300 attempts last fifty minutes.
- **Reopen blocked entries.** Once the exporter has caught up, a blocked `CORRELATE_MESSAGE` or `AGGREGATE_CHANGED`
  entry is reopened in the outbox store, see
  [how to open a blocked entry again](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#how-long-it-tries-and-how-to-open-a-blocked-entry-again).
  Expect the pushed values to be the ones of the moment the entry is dispatched, which is what you want.
- **Leave the cluster alone.** Its readiness stays `UP`, and restarting it does not bring the exporter or the
  storage back sooner.

## What does not recover on its own yet

These are the known gaps of the current version.

1. **An entry waiting for a stopped exporter is blocked after about eight minutes.** Somebody has to reopen
   it by hand.
1. **A workflow VanillaBP did not see start**, for example one started by another application, has no row which
   names its adapter. For such a workflow, a node
   which knows nothing about it (after a restart, or a second node) answers `WorkflowNotFoundException` while the
   exporter stands still, and drops a planned entry as stale. A workflow which version 1 started gets its row at its
   first `aggregateChanged` without a task id, as long as the read model works at that moment. A workflow started
   by another application gets it the same way.
