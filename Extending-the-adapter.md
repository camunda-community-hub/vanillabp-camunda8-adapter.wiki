An extension is not an application. It plugs into the deployment pipeline of this adapter through
`ExtensionWiringService`, works on the same BPMN files, talks to the same cluster and goes down in the same
shutdown. The VanillaBP Business Cockpit's Camunda 8 half is one, and yours may be another. This page lists what
this adapter hands over so that an extension does not write a second version of a rule which was decided once.

Everything here is the adapter's own API, not VanillaBP's. What is the same on every BPMS is in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki), and you use that first. This
page is only the Camunda 8 part, which cannot live anywhere else.

1. [Which run you are in](#which-run-you-are-in)<br>
   The one object the pipeline hands you, and the two ids on it.
1. [Reading a model without changing it](#reading-a-model-without-changing-it)<br>
   The user tasks a file declares, and why you do not call the deploying method for them.
1. [Opening a worker](#opening-a-worker)<br>
   The three calls a worker of yours goes through, and what each of them buys.
1. [Serving a listener job](#serving-a-listener-job)<br>
   The protocol, and what a listener whose failure leaves no retries may expect during a shutdown.
1. [Going down with the adapter](#going-down-with-the-adapter)<br>
   Registering your own shutdown, so the client is not closed under your workers.
1. [Asking the cluster](#asking-the-cluster)<br>
   Searching for a workflow, reading a 404, and how long the exporter may lag.
1. [Testing against a cluster](#testing-against-a-cluster)<br>
   The published Testcontainers cluster this adapter itself is tested against.

## Which run you are in

Your `wireBpmn` receives a `Camunda8ProcessingContext`. The pipeline runs once per configured Camunda 8 adapter.
Each run works on that adapter's own copy of the workflow module's files, so `getAdapterId()` and
`getWorkflowModuleId()` tell the runs apart. Do not read the adapter id back from the identifiers in the model.
Two adapter ids may avoid name clashes differently, and then the identifiers do not tell you.

`getMultiInstanceRegistry()` answers which multi-instance elements enclose an element. Camunda 8 tells a job its
own element id and nothing about the iteration it runs in, so the adapter reads the chain from the model while
deploying. Ask the registry while you serve a job, not while you wire, because what it holds grows while the
pipeline runs.

Where the element belongs to a process another one calls, the answer begins with the elements enclosing the CALL
ACTIVITY and ends with the ones enclosing the element itself. The adapter works out that part of the chain once
all BPMN files of a workflow module are wired. It is the last thing to reach the registry, so the line between
wiring and serving a job matters here more than anywhere else. The elements it names may also cover more call
paths than the current instance took. The variables of a path which did not run are not in the job. So read the
values, not the names, to keep that straight.

## Reading a model without changing it

`Camunda8TaskWiring.readUserTasksOf(model, bpmnProcessId, workflowModuleId, filename)` reports the
Camunda-managed user tasks of one process and touches nothing.

Its sibling `userTasksOf` reports the same list and writes the version-1-compatible lifecycle listeners into the
model. Calling it a second time adds no second set of listeners, but that is no reason to call it. Nothing
about the pipeline promises that the adapter ran before you. And writing listeners into a model the adapter owns
is not your job. Read with the reading method.

## Opening a worker

Build the worker with the adapter's client, which you get from
`Camunda8ClientFactoryRegistry.getFactory(adapterId)`. Then the builder goes through three calls of
`Camunda8Workers`. Each of them exists because one decision about a worker is not yours to make:

```java
var builder = clientFactory.getClient().newWorker().jobType(jobType).handler(...);
Camunda8Workers.applyWorkerOptions(builder, adapterId, jobType, clientFactory.getConfiguration(), metrics);
Camunda8Workers.leaseTheActivations(builder, clientFactory.getConfiguration());
JobWorker worker = Camunda8Workers.open(builder, clientFactory);
```

`applyWorkerOptions` sets the two things a worker cannot inherit from the client: the job counters, which carry the
adapter id and the job type, and the stream timeout. If you leave it out, your worker is not a quieter worker. It is
missing from [what an operator gets to see](Configuration#what-an-operator-gets-to-see). The counters are where
somebody looks to find out how much work is queued in front of the execution slots.

`leaseTheActivations` takes a lease on every activation where the application asked for one and the release line has
one. It is separate from the call above on purpose, because a worker which can ever serve an asynchronous task must
not lease: such a task is completed in phase two by a dispatcher holding no token. If you leave it out, your worker
does not lease although the application configured it to. That causes the starvation which
[`job-lease`](Configuration#a-job-somebody-else-holds) exists to prevent: two components serve one job type with
different opinions about the lease. Why there is no default, and what a lease costs a rollback, is in
[decision 36](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#36-a-job-this-adapter-holds-from-the-activation-to-the-answer-leases-it-and-the-application-says-whether).

`open` opens the worker and counts it among the workers of this adapter id. If you leave it out and call
`builder.open()` yourself, the worker runs, but it is a connection nobody counted. The workers of one client share its
connection pool, and the adapter holds the number of open workers against that pool while the application starts
(see [the connection pool](Sizing#the-connection-pool)). A worker missing from the count is missing from that sum. So
an application which fitted while the adapter counted alone can cross the limit without any warning. Then every
job waits up to a `request-timeout`, with no line in the log.

None of the three can be made automatic. For the adapter to see a worker it did not open, it would have to hand the
client an implementation of a client interface, and the Camunda client adds methods to its interfaces in patch
releases. The adapter would then break on an upgrade of the cluster nobody asked it about. So the three calls are the
price of an extension opening workers on somebody else's client, and this page is where they are written down.

Two details about the check, if you open workers after your extension started. It runs on every `open`, so it checks
the number which is true at that moment. Open five workers past the limit, and the message names the first one
which crossed it, not all five. And an extension which brings a CLIENT OF ITS OWN has a connection pool of its own, so
its workers are none of this adapter's business. Such a worker does not go through `open`, and nothing about it is
counted or warned about. You size that pool yourself.

How long a job of yours stays locked is not a setting of your own either.
`clientFactory.getJobTimeoutResolver().jobTimeoutFor(workflowModuleId, bpmnProcessId, taskDefinition)` answers
what `job-timeout` resolves to over [the four levels](Configuration#connecting-to-a-cluster), so a workflow
module which raised the adapter's lock raised yours with it.

## Serving a listener job

A listener job holds back a transition which the cluster is already in the middle of, so it is always
answered. Run it through

```java
Camunda8ListenerJobs.completeOrFail(
    adapterId, jobClient, job, drain, kind, name, bpmnProcessId,
    () -> Camunda8ListenerJobs.Failure.NO_RETRIES_LEFT,
    () -> { ...your listener...; return Map.of(); });
```

The `drain` is `clientFactory.drainOf(workflowModuleId)`: the adapter's own, not one of yours. The protocol does
three things. It registers the job, so the shutdown waits for your handler. It repeats a command which the cluster
rejected for backpressure. And it leaves a job cut off by a shutdown to its lock.

That last part is what a listener whose failure leaves no retries depends on. With no attempt left, failing the job
IS the incident. That is the right answer to a defect and the wrong answer to a restart: nobody abandoned that
work, the application was asked to stop. A job left to its lock is handed out again when the lock expires, with
its retries untouched. A listener which answers the cluster itself gets an incident on every rolling restart which
catches one of its jobs in flight.

## Going down with the adapter

When you open workers of a workflow module, say so:

```java
var registration = clientFactory.workflowModuleStarted(workflowModuleId, () -> closeMyWorkers());
```

and close that registration when your workers are down. A module holds one hook per party which opened workers for
it. The hooks run in reverse registration order, so yours goes down before the adapter's. The client closes last,
which matters more than it looks. An activation request parked at the cluster when its client is closed stays
parked. A job created within the request timeout after that waits for its lock before any worker sees it.

## Asking the cluster

A search for a workflow of this adapter is three conditions, and `Camunda8Searches` builds them:

```java
client.newProcessInstanceSearchRequest()
      .filter(filter -> Camunda8Searches.scopedTo(
          filter, scopedBpmnProcessId, tenantId, aggregateIdVariableName, workflowAggregateId))
```

The one which is easy to get wrong is the variable value: the cluster stores every variable as JSON and compares
against that JSON verbatim, so an aggregate id travels with its quotes.
`Camunda8VariableFilters.aggregateIdSearchValue` is that single expression. If a search builds even one condition
differently, it does not fail. It answers nothing, and nothing looks exactly like a workflow which was never
started. `byAggregateId` is the same search over every process and tenant, which is what a probe asks. Both only
ADD conditions, so you may narrow further.

`Camunda8Errors.notFound(throwable)` recognises the cluster's "I do not hold that" on both transports: the REST
`404` and the gRPC `NOT_FOUND`. Reading only one of them turns the other transport's answer into a hard failure.

`clientFactory.getConfiguration().workflowVisibilityWindow()` says how long that answer may mean "not yet". The
number belongs to the cluster, not to the reader. An operator who raises
[`workflow-visibility-timeout`](Configuration#connecting-to-a-cluster) for a slow exporter raises it once. A
reader with a window of its own keeps dropping what the adapter now waits for.

## Testing against a cluster

The cluster this adapter is tested against is published:

```xml
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda8-adapter-test-support</artifactId>
  <version>2.0.0-8.10</version>
  <scope>test</scope>
</dependency>
```

Take the version of the [release line](Home#which-release-line-to-use) you build against: the image follows the
client the line pins, so your tests meet the oldest cluster your artifacts accept.

`ClusterUnderTest.cluster()` is the everyday cluster, `cluster(logName)` the same one where a module starts more
than one, `withAuthentication()` an installation with its authentication switched on, and `clusterWithTenants()`
plus `createTenant(restAddress, tenantId)` the tenant separation
[`by-adapter`](Configuration#keeping-workflow-modules-apart) deploys into. `ClusterLog.FILE` names the file every
container of the module wrote. Attach that file to a red build. A container is removed with the run, and
afterwards a test which timed out looks the same as a cluster which never handed the job out.
