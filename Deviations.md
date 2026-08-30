Where this adapter does not deliver what VanillaBP's platform-wide contract promises. Each entry names the gap and,
where there is one, what will close it. The full explanation lives in the adapter's
[`README.md`](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md), which is
linked per entry.

Everything not listed here works as the [VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)
describes it. The two-phase start and the at-least-once dispatch are not deviations but what a remote BPMS looks
like in VanillaBP.

1. [A cluster without secondary storage cannot be asked about workflows](#a-cluster-without-secondary-storage-cannot-be-asked-about-workflows)
1. [An operation on a workflow this node never touched may not find it](#an-operation-on-a-workflow-this-node-never-touched-may-not-find-it)
1. [`cancelUserTask` is not supported](#cancelusertask-is-not-supported)
1. [`@TaskEvent CANCELED` is not delivered for service tasks](#taskevent-canceled-is-not-delivered-for-service-tasks)
1. [A cancelled workflow reports no end](#a-cancelled-workflow-reports-no-end)
1. [Conditional events do not exist](#conditional-events-do-not-exist)
1. [Multi-instance has no loop cardinality](#multi-instance-has-no-loop-cardinality)
1. [A client certificate cannot be sent to the cluster](#a-client-certificate-cannot-be-sent-to-the-cluster)
1. [Message deduplication lasts as long as the message TTL](#message-deduplication-lasts-as-long-as-the-message-ttl)
1. [A delivery can be late when its activation is lost on the way](#a-delivery-can-be-late-when-its-activation-is-lost-on-the-way)
1. [A native image decodes gzip and deflate only](#a-native-image-decodes-gzip-and-deflate-only)

## A cluster without secondary storage cannot be asked about workflows

Finding a workflow by its aggregate's ID is a query-API search, and a cluster without secondary storage has no
query API. Five things depend on it, and each degrades differently:

- **the awareness probe** answers optimistically with a one-time WARN, which is fine while Camunda 8 is the only
  BPMS. In a [migration setup](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) a
  wrong "yes" would route the operation to the wrong BPMS, and VanillaBP does not let it come to that: the adapter
  reports that it cannot locate workflows, and a workflow module which prioritizes it next to another adapter ends
  the boot with a message naming the ways out (one of them is accepting the routing by list order);
- **`aggregateChanged`** fails with a guiding message instead of pretending the push happened. Completing a task
  pushes the shared values as well, so a task the workflow waits at is the way out;
- **version boundaries naming a `zeebe:versionTag`** match nothing, reported once. Boundaries made of numbers keep
  working;
- **the viewer** reports the definitions this application version deployed plus a `null` element history, the
  SPI's documented "not supported by the underlying BPMS";
- **two adapter ids on ONE cluster** do not boot at all, which is the one case that does not degrade quietly. Keys
  are unique per cluster, so telling the two scopes apart is a query-API question, and the startup says so naming
  both ids. This is the setup a migration from tenants to prefixes uses, see
  [Two adapter ids on one cluster](Configuration#two-adapter-ids-on-one-cluster). A single Camunda 8 adapter id is
  not affected.

Configure secondary storage for the cluster and all five work. Which calls search and which do not is listed on
[Cluster APIs](Cluster-APIs); the one which surprises people is message correlation, where publishing the message
needs no search but locating the workflow before it does.

The adapter finds out once, while it starts processing a workflow module: it searches for one item and keeps the
answer for the rest of the run. So a search failing later is not read as "this cluster has no query API" but as
what it is, an outage, and the adapter reports the cluster as unavailable instead of quietly answering
optimistically. Note that a cluster refuses a search with the same answer when your credentials are not allowed to
read what the adapter asks for, and nothing in that answer separates the two. The adapter therefore names both
possibilities in every message about this state, and the second one is worth checking when a cluster you know has
secondary storage still says it cannot be searched.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#what-needs-a-cluster-which-can-be-searched)

## An operation on a workflow this node never touched may not find it

The query API is eventually consistent, so a workflow started moments ago is not searchable yet. VanillaBP waits
that out where it knows this cluster holds the workflow, which covers the everyday "start a workflow, then
correlate the message which lets it continue" (window:
[`workflow-visibility-timeout`](Configuration#timeouts-and-worker-settings)). What it cannot cover is an application running on several
nodes without a shared adapter cache: an operation reaching a node which neither started the workflow nor received
a delivery for it has no such knowledge and fails with `WorkflowNotFoundException` while the cluster catches up.
Retrying the business operation works, and so does providing a shared `WorkflowAdapterCache`.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#eventual-consistency-of-the-query-api)

## `cancelUserTask` is not supported

No Camunda 8 cluster up to 8.9 offers a command to cancel a Camunda-managed user task by BPMN error, so the
operation throws a guiding error naming your release line rather than pretending to work. The task listeners it
needs arrive with 8.10, so support for it can only ever come on a line built against 8.10 or later.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#cancel-user-task)

## `@TaskEvent CANCELED` is not delivered for service tasks

An open asynchronous task whose activity is canceled (interrupting boundary event, instance termination) notifies
nobody, because Zeebe does not tell workers about canceled jobs. The `canceling` event type it needs landed in
8.10.0-alpha2, so this can only ever work on a line built against 8.10 or later.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#task-cancellation-is-not-reported)

## A cancelled workflow reports no end

`@WorkflowEnded` methods are called for COMPLETED instances only: the cluster runs end listeners when an instance
completes, and a cancelled one is removed without them, so the kind `TERMINATED` never arrives. This waits on the
same event type from 8.10 and therefore on a line built against it. That the notification does not name the end
event reached is structural, since the listener sits on the process element rather than on the end event.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#the-end-of-a-workflow)

## Conditional events do not exist

Camunda 8 has no conditional start, catch or boundary events, and a model carrying one is rejected while deploying.
Pushing a changed aggregate is still useful, since the cluster evaluates a gateway behind the current element
against the values it was given. Nothing announced.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#conditional-events)

## Multi-instance has no loop cardinality

A multi-instance element on Camunda 8 always iterates over a collection, and the engine reports neither the number
of instances nor, to a nested task, the iteration of the element around it. `@MultiInstanceElement`,
`@MultiInstanceIndex` and `@MultiInstanceTotal` work nevertheless: the adapter adds input mappings per
multi-instance element while deploying, which carry the missing values. What stays is the model: a cardinality has
to become a collection. Nothing announced.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#multi-instance)

## A client certificate cannot be sent to the cluster

The Camunda Java client offers no keystore for its own gRPC or REST connection on any release line this adapter
builds against, so a cluster which demands a client certificate is out of reach. What it does offer is the
certificate authority its TLS certificate is verified against
([`auth.ca-certificate-path`](Configuration#transport-security)) and the authority the certificate is checked for
(`override-authority`), which covers a private CA and a gateway answering under another name. The keystore and
truststore of the `auth` block belong to the token request against the identity provider rather than to the
cluster. Nothing announced.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#client-certificates-for-the-cluster-connection)

## Message deduplication lasts as long as the message TTL

A message correlated WITH a correlation id is deduplicated engine-side, because a message id derived from the same
values as the outbox' idempotency key travels to the cluster, and only for as long as the cluster keeps the message.
A redelivery after the TTL could correlate a second time. That is the uniqueness window of the engine's own
mechanism, not something the adapter can widen. It is also the LONGER of the two nets: the platform's outbox
deduplicates only what is still waiting for its dispatch, so a second legitimate correlation of the same message
name and correlation id for one aggregate is refused by the cluster for the TTL — one hour unless you set
`message-time-to-live`.

What the derived message id DOES tell apart are separate activations of a BPMN element: the elements of a
multi-instance activity carry their own, so their correlations are separate messages for the cluster as well. What
is left is a scope repeating within ONE activation, or a correlation planned outside any — a REST endpoint — and
there varying the correlation id per round is the way around it.

The adapter does not pass a refusal off as a redelivery: it logs the cluster's answer naming both readings, a
repetition of something which already reached the cluster and a second correlation which is now lost, because from
here the two look the same. VanillaBP's own net is described on
[Message correlation](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation#idempotency);
this one is the longer of the two and lives in the cluster.

Shortening the TTL is not. The cluster forgets an expired message id on a sweep of its own rather than at the moment
it expires: measured against `camunda/camunda:8.9.16` on 2026-08-27, a two-second TTL was still deduplicating five
seconds later and forgotten after 75.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#message-deduplication-lasts-for-the-message-ttl)

## A delivery can be late when its activation is lost on the way

Activating a job is a round trip, and the cluster locks the job before the worker holds it. Where the request
it was activated for has ended by then, the job carries a lock for a worker which never saw it. A loaded machine
is enough for that, or a connection which died while the request waited. Measured against `camunda/camunda:8.9.16`:
where the gateway notices, it hands the job back to the broker at once and the next poll of that worker gets it,
25 ms later in the measurement; where it does not notice, the job keeps its lock and returns when the lock runs
out, 20.2 to 21.1 seconds at a twenty second job timeout.

Nothing is lost. What an application sees is a task delivery which is late by at most the
[`job-timeout`](Configuration#timeouts-and-worker-settings) of that task, and the CREATED and CANCELED
notification of a user task can be late the same way, since both travel as listener jobs. Shortening the timeout
shortens the delay and costs something in return: it is the lock a handler runs under, so below what a handler
needs it buys a second delivery of work which is still running.

A notification staying away far LONGER than the job timeout has been seen once and is not explained by either
shape. If you meet it, the question to answer is what the cluster says about the job at that moment: one it still
reports as `CREATED` was waiting to be fetched and nobody fetched it, while one which is gone reached somebody.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#a-job-activated-for-a-worker-which-never-saw-it)

## A native image decodes gzip and deflate only

Apache HttpClient 5, which the adapter talks REST through, can decode zstd and brotli responses where those
libraries are on the classpath. In a native image they are not, and the adapter takes both decoders out of the image
deliberately: the absent libraries end the image build, because a native build resolves every type a reachable
method names. Adding `zstd-jni` or `brotli4j` to the application does not bring them back. Camunda serves its REST
API gzip-compressed, and the client asks the cluster for what it can decode, so this shows up as a slightly larger
response body and nothing else. On the JVM nothing changes.
[Details](https://github.com/vanillabp/camunda8-adapter/blob/main/README.md#native-images)
