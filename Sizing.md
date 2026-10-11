Before an application goes live somebody asks how big it has to be. On Camunda 8 the answer is four numbers. Where each
of them is written, it reads like a footnote, so this page puts them next to each other.

Everything here is about one adapter id. An adapter id owns one Camunda client, and every number below belongs to
that client, so an application with two configured clusters works the page out twice.

1. [What one worker costs](#what-one-worker-costs)<br>
   One HTTP connection, no thread, a few dozen kilobytes of heap.
1. [How many workers your application opens](#how-many-workers-your-application-opens)<br>
   One per BPMN process and per kind, so the number grows with your models rather than with your workflow modules.
1. [The connection pool](#the-connection-pool)<br>
   One hundred connections unless you say otherwise, and what a job pays above that.
1. [How many handlers run at once](#how-many-handlers-run-at-once)<br>
   The execution slots, which are a different limit from the pool.
1. [How long a shutdown takes](#how-long-a-shutdown-takes)<br>
   The grace has to carry the drain, and the runtime has to carry the grace.
1. [Working the four numbers out](#working-the-four-numbers-out)<br>
   An application with 35 processes, start to finish.

The adapter says at startup where two of these numbers do not fit each other. So a wrong sizing shows up as a
warning in the block your application writes while it boots, not as something you find out under load. Reading the
page first is still cheaper.

## What one worker costs

A job worker is a subscription which keeps one REST request open at the cluster and waits for work to arrive in it.
That request is the whole price:

| what it takes    | per worker |
|------------------|------------|
| HTTP connections | exactly 1 |
| threads          | 0 |
| heap             | 34 to 76 KiB |

The connection is the number a sizing rests on. It is not an average: fifty workers held fifty sockets to the
cluster and a hundred held a hundred, on all three release lines. It was measured on 2026-09-27, and the conditions
and the readings are in the adapter's
[README](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#how-many-workers-an-application-opens-and-what-one-costs).

There is no thread per worker, because the client runs every worker on the executor the adapter hands it. That
executor has as many threads as [`worker-threads`](#how-many-handlers-run-at-once) says, not as many as there are
workers. The heap figure is a rough guide, not an exact count: even a thousand workers take tens of megabytes,
which no application sizes against.

## How many workers your application opens

A worker subscribes to a JOB TYPE, and the adapter opens one worker per job type it has to serve. Most job types
carry the BPMN process in them, so the number grows with the processes of a workflow module and not with the module:

| kind of worker     | one per |
|--------------------|---------|
| task               | task definition |
| user-task listener | Camunda-managed user task |
| modelled listener  | job type somebody modelled |
| start event        | start event the cluster fires on its own, not in a called process |
| workflow end       | process with a `@WorkflowEnded` method, not a called process |
| cancel listener    | process, on the `8.10` line |

So to count them, add up the task definitions of every workflow module of this adapter id. Then add one per
process for each of the other kinds your models use. Our own Spring Boot test application deploys 35 processes. It
opens 85 workers on the `8.8` and `8.9` lines, and 115 on the `8.10` line, where the cancel listener comes on top.

What each job type is composed of, and why two processes do not share a worker, is in the
[README](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#how-many-workers-an-application-opens-and-what-one-costs).
The short version: a worker is served the jobs of the type it names, and one worker for several processes would
have to take the longest job timeout of all of them and fetch every variable any of them declares.

## The connection pool

The Camunda client keeps at most **100** HTTP connections, the same number in the `8.8`, `8.9` and `8.10` clients.
Every worker holds one of them while it waits, and the commands your application sends need connections from the
same pool.

Above that number the surplus workers take turns. Their request is queued inside the client and goes out when a
connection becomes free. A connection becomes free when the request holding it has waited out its
[`request-timeout`](Configuration#timeouts-and-worker-settings), ten seconds by default. So a job which such a
worker was waiting for arrives up to ten seconds late, on every workflow start, and nothing in the log says why.

Measured on 2026-09-26 against `camunda/camunda:8.10.0-rc1`: 115 workers on the client's 100 connections delivered
in 10412 ms, the same 115 on a pool of 256 in 215 ms, and 92 workers on the client's 100 in 184 ms. What
decides this is the number of workers against the size of the pool, not the version of the client.

```yaml
vanillabp:
  adapters:
    myengine:
      max-http-connections: 256
```

Give the pool one connection per worker and as many again for everything else the adapter sends. The adapter counts
the workers open on your client and compares them with the pool. Where they do not fit, it warns and names both
numbers and this key. It raises nothing on its own. How many connections your application opens against your
cluster is a decision about your resources. A proxy with a connection budget, or twenty replicas of the same
application, are things only you can see
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#50-the-adapter-says-that-the-workers-outgrew-the-connection-pool-and-raises-nothing).

A client which activates over gRPC is not bound by this pool, and the adapter says nothing for it.

## How many handlers run at once

The pool decides how many workers can WAIT. How many of your `@WorkflowTask` methods RUN at the same time is a
different number, `worker-threads`, and it defaults to **4** platform threads per adapter id.

Size it against your database connection pool rather than against the CPU: every handler holds a connection for the
length of the transaction VanillaBP opened around it, and the usual pools are ten (HikariCP) to twenty (Agroal)
connections wide. All workers of one adapter id draw from these slots, across every workflow module that adapter
serves, so a handler which blocks slows down work which has nothing to do with it.

While every slot is busy the workers stop asking for work. A job they could not run would only wait for a slot while the
lock it came with runs out. So it stays at the cluster, where another node of your application can take it
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#18-the-adapter-supplies-the-executor-and-a-worker-asks-for-work-only-while-a-slot-is-free).

[How many handlers run at once](Configuration#how-many-handlers-run-at-once) says what to set it to, what
`worker-threads: virtual` changes and what a handler which never returns costs.

## How long a shutdown takes

A shutdown closes the workers of a workflow module and then waits `shutdown-grace`, **`PT20S`** by default, for two
things: the handlers which are still inside your application, and the cluster letting go of the activation requests
those workers parked. The second part keeps the next application start from waiting for a lock
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#6-a-restart-waits-for-the-cluster-to-let-go-of-the-workers).

Closing a worker does not cancel the request it has in flight, so the wait cannot be shorter than one
`request-timeout`. And this is where the pool comes back. The workers which found no connection have their request
QUEUED in the client. That request still goes out once a connection becomes free, and then it waits a request
timeout of its own. So the workers come in rounds of the pool size, and every round costs a full `request-timeout`:

| workers against a pool of 100 | rounds | grace the shutdown needs |
|-------------------------------|--------|--------------------------|
| up to 100                     | 1      | 12 s |
| 101 to 200                    | 2      | 22 s |
| 201 to 300                    | 3      | 32 s |

Ten seconds per round at the default `request-timeout`, plus two for the last worker to report itself closed.
Measured on 2026-09-28 against `camunda/camunda:8.9.21` with a client pool of 30: one round of workers was
released after 5.6 and 6.3 seconds, two rounds after 15.4 and three rounds after 25.5. Where a shutdown lands
inside its last round depends on how far that round had got when the workers were closed. So plan for the whole
round. The two extra seconds come from the run which ran out of time: 115 workers on a pool of 100 are two rounds, and
that application gave up after its grace of 20045 ms with its workers still holding a request.

The grace has a ceiling as well. Spring Boot's `spring.lifecycle.timeout-per-shutdown-phase` and Kubernetes'
`terminationGracePeriodSeconds` both default to **30 seconds**, and the application is killed when that runs out,
which is the opposite of what the grace is for. So the third row of the table has no grace which fits: an
application above two rounds of its pool raises `max-http-connections` rather than the grace. The adapter warns at
startup in both directions: where the grace is too short for the drain, and where it reaches into the shutdown
budget of the runtime.

`PT0S` switches the waiting off altogether. The shutdown then says at INFO what it left open, and the first job
after the restart waits for `job-timeout`.
[A restart while work is in flight](Configuration#a-restart-while-work-is-in-flight) says what the whole wait
costs, and what a restart costs the application starting next.

## Working the four numbers out

An application with 35 BPMN processes on the `8.9` line, one cluster, Spring Boot with a HikariCP pool of ten:

1. It opens 85 workers, the way our test application counts them. That is 85 connections, no threads and a few
   megabytes of heap.
1. Those 85 fit into the client's 100 connections, but almost nothing is left for the commands the application
   sends, so the pool goes up: `max-http-connections: 256`.
1. `worker-threads` stays at 4. A handler holds one of the ten database connections for the length of its
   transaction, and the rest of the application needs the other six.
1. 85 workers against a pool of 256 are one round, so the drain needs twelve seconds. `PT20S` carries that and
   stays under the 30 seconds Spring Boot and Kubernetes grant. Nothing to change.

Add a second workflow module with another 35 processes and only the first two steps move: 170 workers, and a pool of
`384`. Had the pool stayed at the client's 100, those 170 workers would be two rounds of it. Every workflow start
would then pay up to ten seconds, and every restart would need a grace of 22 seconds. Your application would get
both as warnings while it boots. That is the same advice as on this page, only later.
