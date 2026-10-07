Where this adapter does not deliver what VanillaBP's platform-wide contract promises. Each entry names the gap and,
where there is one, what will close it. The full explanation lives in the adapter's
[`README.md`](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md), which is
linked per entry.

Everything not listed here works as the [VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)
describes it. The two-phase start and the at-least-once dispatch are not deviations but what a remote BPMS looks
like in VanillaBP.

1. [The cluster has to be one the adapter can search](#the-cluster-has-to-be-one-the-adapter-can-search)
1. [An operation on a workflow this node never touched may not find it](#an-operation-on-a-workflow-this-node-never-touched-may-not-find-it)
1. [`cancelUserTask` is not supported](#cancelusertask-is-not-supported)
1. [`@TaskEvent CANCELED` arrives at the next wake-up of the workflow](#taskevent-canceled-arrives-at-the-next-wake-up-of-the-workflow)
1. [A cancelled workflow reports no end before line 8.10](#a-cancelled-workflow-reports-no-end-before-line-810)
1. [A business key is never read back](#a-business-key-is-never-read-back)
1. [Conditional events do not exist](#conditional-events-do-not-exist)
1. [An error nobody catches stops at an incident](#an-error-nobody-catches-stops-at-an-incident)
1. [An escalation nobody catches leaves no trace](#an-escalation-nobody-catches-leaves-no-trace)
1. [A transaction subprocess is between your model and the cluster](#a-transaction-subprocess-is-between-your-model-and-the-cluster)
1. [Multi-instance has no loop cardinality](#multi-instance-has-no-loop-cardinality)
1. [A timer's time zone is the cluster's answer](#a-timers-time-zone-is-the-clusters-answer)
1. [A client certificate cannot be sent to the cluster](#a-client-certificate-cannot-be-sent-to-the-cluster)
1. [Message deduplication lasts as long as the message TTL](#message-deduplication-lasts-as-long-as-the-message-ttl)
1. [A delivery can be late when its activation is lost on the way](#a-delivery-can-be-late-when-its-activation-is-lost-on-the-way)
1. [An element another runtime serves is not checked](#an-element-another-runtime-serves-is-not-checked)
1. [The job worker flavour of an ad-hoc subprocess is not served](#the-job-worker-flavour-of-an-ad-hoc-subprocess-is-not-served)
1. [A listener whose job type no method names needs a line where you claim the process](#a-listener-whose-job-type-no-method-names-needs-a-line-where-you-claim-the-process)
1. [A user task a job worker serves is not served, and refused where you claim the process](#a-user-task-a-job-worker-serves-is-not-served-and-refused-where-you-claim-the-process)
1. [A job type written as an expression is refused where you claim the process](#a-job-type-written-as-an-expression-is-refused-where-you-claim-the-process)
1. [A form reference written as an expression is refused where you claim the process](#a-form-reference-written-as-an-expression-is-refused-where-you-claim-the-process)
1. [A native image decodes gzip and deflate only](#a-native-image-decodes-gzip-and-deflate-only)
1. [Compensation handlers run in no fixed order](#compensation-handlers-run-in-no-fixed-order)
1. [Each compensation handler runs in a transaction of its own](#each-compensation-handler-runs-in-a-transaction-of-its-own)
1. [A standard loop is refused while deploying](#a-standard-loop-is-refused-while-deploying)

## The cluster has to be one the adapter can search

This is a requirement rather than a deviation, and it is listed here because it used to be one. Finding a workflow
by its aggregate's ID is a search, and so is everything the viewer and the version catalog ask. A cluster started
without secondary storage answers none of them, and neither does one whose credentials may not read what the
adapter asks for. The adapter says so while it deploys a workflow module and the boot ends there, instead of
running on with a second answer behind every question. Which calls search and which do not is listed on
[Cluster APIs](Cluster-APIs); the one which surprises people is message correlation, where publishing the message
needs no search but locating the workflow before it does.

What you get from the start where a cluster refuses is one message naming the adapter, both reasons a cluster has
for refusing, what to do about each of them, and what the adapter would not be able to do. An adapter which is not
the first-priority adapter of a workflow module and carries
[`deployment-failure: warn`](Configuration#boot-behavior) boots degraded with a warning instead - the way out for
Camunda 8 as the OLD BPMS of a
[migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) away from such a
cluster. That takes one more property, and the next start asks for it: an adapter which deployed nothing cannot
answer the BPMS election either, so a workflow module serving two adapters also needs
`vanillabp.workflow-modules.<id>.election.guessing-adapters: ACCEPTED`.

Two checks degrade on such a boot. The
[message-name check of `correlateMessage`](Configuration#the-bpmn-model-for-camunda-8) reads the models the
cluster holds for the ids the application declares, and a cluster which cannot be searched cannot hand them over. The
check then stays silent instead of refusing - a mistyped message name is published anyway and buffered by the
cluster until its time-to-live passes, which is the cost of a cluster that cannot be asked.

The other one is the question
[which of your names the cluster already held](Configuration#a-name-the-cluster-already-held), which is two searches
and nothing else. Without them a process id another application deployed first is never mentioned, and the same holds
for a decision id. What still works on such a boot is the half which needs no search: the names two of your own
workflow modules share are read out of the BPMN and DMN files being deployed, decision ids included, so those are
reported either way.

The reason both are named every time: a cluster refuses a search with the same answer whether it has no secondary
storage or whether your credentials are not allowed to read what the adapter asks for, and nothing in that answer
separates the two. So the credentials are the thing to check where a cluster you know has secondary storage still
says it cannot be searched, and they are what to suspect where an application which ran for weeks suddenly reports
searches as an outage.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#what-needs-a-cluster-which-can-be-searched)

## An operation on a workflow this node never touched may not find it

The query API is eventually consistent, so a workflow started moments ago is not searchable yet. VanillaBP waits
that out where it knows this cluster holds the workflow, which covers the everyday "start a workflow, then
correlate the message which lets it continue" (window:
[`workflow-visibility-timeout`](Configuration#timeouts-and-worker-settings)). What it cannot cover is an application running on several
nodes without a shared adapter cache: an operation reaching a node which neither started the workflow nor received
a delivery for it has no such knowledge and fails with `WorkflowNotFoundException` while the cluster catches up.
Retrying the business operation works, and so does providing a shared `WorkflowAdapterCache`.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#eventual-consistency-of-the-query-api)

## `cancelUserTask` is not supported

No Camunda 8 cluster up to 8.9 offers a command to cancel a Camunda-managed user task by BPMN error, so the
operation throws a guiding error naming your release line rather than pretending to work. The task listeners it
needs arrive with 8.10, so support for it can only ever come on a line built against 8.10 or later.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#cancel-user-task)

## `@TaskEvent CANCELED` arrives at the next wake-up of the workflow

Zeebe tells no worker about a job it took away, so an open asynchronous task whose activity is canceled by an
interrupting boundary event notifies nobody at the moment it goes. The event arrives one moment later instead:
whenever the cluster hands your application a job of that workflow, VanillaBP looks at the tasks it still
believes are open in it, asks the cluster about each of them, and reports the ones which are gone as
`CANCELED`.

The cheapest question comes first. VanillaBP asks the ENGINE whether it still holds the process instance those
tasks belong to, once per workflow rather than once per task, and a "not found" there answers the whole list:
an instance the engine has forgotten holds nothing open. Only where the instance is still running is a task
asked about on its own.

The task question is asked per record, so one Camunda-managed user task in a model costs the other tasks of it
nothing. A user task is delivered through its listener job and VanillaBP keeps the USER-TASK key for it, which a
job command answers "not found" for as long as the task is open - so a record naming such a user task is left
alone, while the service tasks of the same workflow are reported as usual. Three cases stay wide: a BPMN process
you declare without deploying a model, where nothing says which of its tasks is a user task; a record which
kept no task definition at all; and a user task carrying an `updating` listener of a job type your application
does not serve, which is the one below.

A user task is not asked about by default, and
[`probe-open-user-tasks`](Configuration#asking-about-open-user-tasks) is what adds the question. You need it
where a user task can be completed or removed past VanillaBP - a task list completing it, or an operator - and
you do not need it for the everyday case, because VanillaBP writes a `canceling` listener next to every user
task it manages and the cluster reports `CANCELED` straight from there.

Where you switch it on, know what the question costs. It is an empty update, and the cluster fires a modelled
`updating` task listener on it although nothing changes. VanillaBP recognises the job it caused - by the action
it sent and by the empty list of changed attributes - and closes it without calling your method, so a listener
YOUR application serves costs one job and nothing else. A listener of a job type your application does not serve
is a different matter: to that worker the probe is a real update, and a job nobody answers leaves the task in
state `UPDATING` for fifteen seconds while assigning and completing it are refused. VanillaBP therefore sends no
probe for such an element at all and says nothing about its tasks.

What is left of the deviation is the timing. A workflow which walks into a timer or a message wait after the
boundary event produces no job, so nothing wakes your application up and the cancellation waits for whatever
comes next: the next job of that workflow, the end of the workflow, or the next operation which names the
task.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#task-cancellation-arrives-at-the-next-wake-up-not-at-the-moment)

## A cancelled workflow reports no end before line 8.10

What a `@WorkflowEnded` method hears depends on your release line.

From the 8.10 line on it hears both kinds. The `cancel` execution listener of the process element fires when
an instance is terminated through the API, so such an instance reports the kind `CANCELED`, and VanillaBP
then reports every task it still believes is open in that instance as `CANCELED`. On the lines before that
one the cluster runs end listeners for COMPLETED instances only, a cancelled instance is removed without
them, and the kind `CANCELED` never arrives. The boot of a workflow module on such a line names every BPMN
process this is about.

Two paths are not cancelations on any line. A terminate end event and an interrupting event subprocess both
COMPLETE the instance, so the end listener runs and your method hears `COMPLETED`, although an open task may
have gone with it.

That the notification does not name the end event reached is structural on every line, since the listener
sits on the process element rather than on the end event.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#the-end-of-a-workflow)

## A business key is never read back

VanillaBP names a workflow by its workflow aggregate, and where a BPMS keeps a business key of its own that
key carries the aggregate's id. Camunda 7 has done that from the beginning. A Camunda 8 cluster before 8.9 has
no such value at all, so there the variable named after the aggregate's id attribute is the only name an
instance carries.

From cluster 8.9 on an instance can hold two names at once, and this adapter writes the aggregate's id into the
business id where you ask for it with
[`aggregate-id-as-business-id`](Configuration#the-aggregates-id-as-the-business-id). That is for reading in
Operate and nothing else. VanillaBP keeps finding a workflow by the variable, on every line, and it never reads
the business id back - so a workflow somebody started past VanillaBP with a business id of its own stays as
invisible as it was.

The platform looks at a business key in two places, and neither of them sees anything here. A start the cluster
reports is read from the name the BPMS holds, and the business key is the first place VanillaBP looks for that
name. A name no workflow aggregate of yours carries ends such a start, which
[Starting workflows](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#how-vanillabp-tells-the-two-apart)
of the platform wiki describes. The second place is a task delivery. One which carries a business key next to
the aggregate's id is refused where the two say different things. This adapter reports no business id in either
place, so a start is read from the variable and a delivery names the workflow once. Both places begin to count
the day this adapter reports the value.

Closed by a line which reports the business id to the platform. Writing it, which is what the key above does,
is the first half.

## Conditional events do not exist

Camunda 8 has no conditional start, catch or boundary events, and a model carrying one is rejected while deploying.
Pushing a changed aggregate is still useful, since the cluster evaluates a gateway behind the current element
against the values it was given. Nothing announced.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#conditional-events)

## An error nobody catches stops at an incident

BPMN leaves this case open on purpose: what happens when no activity in the hierarchy catches a thrown error
is the engine's to decide. This adapter throws the error at the job and never learns what became of it. It
reads the response only to find out whether the command itself failed, so nothing in your application, in a
log line of VanillaBP or in a `@WorkflowEnded` method says that an error went uncaught.

Camunda's own documentation says what the cluster does: an error which matches no catch event raises an
incident named after an unhandled error event, and where the error came from an error end event nobody can
resolve that incident, because the model rather than the data is wrong. An incident is the friendlier of the
two answers a BPMS can give here, since it holds the instance at a place an operator can look at. Camunda 7
gives the other one and ends the workflow quietly, measured and written down
[there](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#an-error-nobody-catches-ends-the-workflow-as-completed).
So this is a case where the same model behaves differently after a migration, and the operations side notices
before the application does.

Giving every code you throw a boundary event is what makes the question go away, see
[where that error goes](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#where-that-error-goes).

## An escalation nobody catches leaves no trace

An escalation is the non-critical sibling of a BPMN error: the activity carries on and somebody is told. Camunda
8 runs the construct, and Camunda's own documentation says what happens when a thrown escalation finds no
matching catch event. No incident is raised and the process simply carries on, so nothing is left behind for
anybody to look at. Unlike an unhandled error, which this cluster does leave an incident for, a wrong escalation
code is a modelling mistake which never announces itself. Camunda 7 is quiet about the same case, measured and
written down
[there](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#an-escalation-nobody-catches-is-simply-dropped),
so this is one thing a model does not gain by moving.

VanillaBP cannot make up for it, and it is worth knowing how little it sees here. An escalation code is
prefixed at deployment the way a message name or a signal name is, and the start reports the codes a workflow
module declares so two modules do not take each other's escalations. Nothing checks that a thrown code is
caught anywhere, and there is no way into an escalation from application code: the cluster's client carries a
throw-error command and no escalation command at all, on the 8.9 lines and on 8.10 alike. See
[an escalation your code cannot raise](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#an-escalation-your-code-cannot-raise).

An interrupting escalation boundary event takes its activity away like any other interrupting boundary event.
An open asynchronous task which goes with it is reported as `@TaskEvent CANCELED` at the next wake-up of the
workflow rather than at the moment it goes, for the reason in
[the entry above](#taskevent-canceled-arrives-at-the-next-wake-up-of-the-workflow): this adapter puts no
listener of its own on a service task and works the cancellation out instead. A Camunda-managed user task is
the other case, where the `canceling` task listener VanillaBP writes next to it is what reports the
cancellation, so there the cluster decides what an interrupting escalation does. Camunda documents that an
interrupting escalation event skips end listeners, which is the detail to check against your release line
before a model depends on the notification.

## A transaction subprocess is between your model and the cluster

BPMN's cancel event may be modelled inside a transaction subprocess and nowhere else. VanillaBP has no notion
of either. The model walk of this adapter visits the process, the service-like tasks, user tasks, catch events,
receive tasks, start events, embedded subprocesses and ad-hoc subprocesses, and a transaction subprocess is
not one of the kinds it treats specially. So nothing is added to such an element and nothing is refused: the
file goes to the cluster as you modelled it, and whether the cluster deploys it is answered by Camunda's own
BPMN coverage reference rather than here. A task drawn inside one is wired like any other task of its process.

Camunda 7 runs the construct, measured and written down
[there](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#a-transaction-subprocess-is-the-engines-alone),
which makes this one of the model questions to settle before a migration rather than after it.

The word cancel means something else everywhere else in these wikis, `cancelTask` and
`WorkflowEnd.Kind.CANCELED` above all, see
[this cancel is not BPMN's cancel event](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#this-cancel-is-not-bpmns-cancel-event).

## Multi-instance has no loop cardinality

A multi-instance element on Camunda 8 always iterates over a collection, and the engine reports neither the number
of instances nor, to a nested task, the iteration of the element around it. `@MultiInstanceElement`,
`@MultiInstanceIndex` and `@MultiInstanceTotal` work nevertheless: the adapter adds input mappings per
multi-instance element while deploying, which carry the missing values. That holds across a call activity as well,
so a task in a called process is told the iteration of its caller, two call activities deep too. A called process
working on a workflow aggregate of its own is the one case which is told nothing, because it runs a business case
of its own rather than a piece of its caller's.

What stays is the model: a cardinality has to become a collection. A fixed number of rounds still has a home,
since the collection is a FEEL expression which has to result in an array and `=for i in 1..5 return i` is one.
The element handed to the handler is then the counter, so `@MultiInstanceElement` answers with the number while
the index and the total answer as usual. That needs the "Input element" field of the modeller
(`zeebe:loopCharacteristics inputElement`) to be filled: without it the cluster gives the entry of the round no
name, and there is nothing to hand over. Where a `@WorkflowTask` method asks for the item of such an element, the
deployment ends the boot and names the task, the element and the field. That holds for an element of a calling
process as well, and the message then names the process the element stands in. Nothing announced.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#multi-instance)

## A timer's time zone is the cluster's answer

A workflow module is meant to behave the same on every BPMS, and a timer is one place where it does not. This
adapter sets no time zone and no clock on the cluster, and it never reads a timer's date, duration or cycle. The
model rewriting it does at deployment stays away from timers as well: it prefixes message names, signal names,
error codes and escalation codes, the job type and the external form reference of a user task, and it adds the
execution listeners VanillaBP needs on the process and on start events. A `timerEventDefinition` is deployed
exactly as you modelled it.

So a timer value which names no zone means whatever the cluster reads it as, and Camunda's own timer
documentation is where that is written rather than here. What VanillaBP can say is that the answer is not the
same everywhere: on Camunda 7 the engine runs in your JVM and reads such a value in the JVM's zone, measured and
written down
[there](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#a-timer-without-a-zone-counts-in-the-jvms-zone).
A model moved between the two can therefore fire at another moment without a line of it changing.

A value carrying its own zone or offset is read the same way everywhere, and a point in time your application
worked out and shared as an `Instant` is too, see
[which time zone a timer counts in](https://github.com/vanillabp/adapter-platform-integration/wiki/Timers#which-time-zone-a-timer-counts-in).

## A client certificate cannot be sent to the cluster

The Camunda Java client offers no keystore for its own gRPC or REST connection on any release line this adapter
builds against, so a cluster which demands a client certificate is out of reach. What it does offer is the
certificate authority its TLS certificate is verified against
([`auth.ca-certificate-path`](Configuration#transport-security)) and the authority the certificate is checked for
(`override-authority`), which covers a private CA and a gateway answering under another name. The keystore and
truststore of the `auth` block belong to the token request against the identity provider rather than to the
cluster. Nothing announced.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#client-certificates-for-the-cluster-connection)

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
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#message-deduplication-lasts-for-the-message-ttl)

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

The first of the two shapes only works for a job which has a retry to be handed back, which is why VanillaBP
models the lifecycle listeners of a user task with one. Version 1 modelled them with none, and such a job dies of
the lost delivery instead: the cluster writes an incident saying `Failed to send activated jobs to client` and the
user task stands in `CREATING`, where no command reaches it any more. The one retry is not a second attempt for a
notification your handler failed. That one is still reported with no retries left, so the first failure raises the
incident. What it costs you once is a new process version per model with a Camunda-managed user task, see
[what the upgrade asks of you](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/UPGRADE.md#your-user-task-models-get-one-new-process-version).

A notification staying away far LONGER than the job timeout has been seen once and is not explained by either
shape. If you meet it, the question to answer is what the cluster says about the job at that moment: one it still
reports as `CREATED` was waiting to be fetched and nobody fetched it, while one which is gone reached somebody.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#a-job-activated-for-a-worker-which-never-saw-it)

## An element another runtime serves is not checked

Where `allow-connectors` is on, VanillaBP stops looking at every element which was built from an element template
and names a job type of its own, which in practice means every outbound connector of your model. It asks for no
`@WorkflowTask` method, opens no worker for the job type, and cannot tell you whether anything on that cluster
serves it. Where no connector runtime is deployed, or where it does not see the tenant your workflow module runs
in, the workflow reaches the element, stops there, and the job ends in an incident once its retries are used up.
No boot check can detect that in advance, which is why the boot writes a warning naming the elements instead, and
why no key silences it.

Two more things the marker costs you. Your model stops being portable: a connector is a Camunda 8 element, the
same model on another BPMS has an element nothing serves, and a
[BPMS migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration) stops at it. And
what a connector does happens outside your workflow aggregate and outside the transaction VanillaBP owns, so a
redelivered job repeats it and no method of yours can make it idempotent.

Two halves of the topic are covered differently. An OUTBOUND connector carries a task definition and is what the
rule is about. An INBOUND connector, on a start event or an intermediate catch event, carries none: it correlates
through a `bpmn:message`, so this version treats it like any other message element, and under `use-prefix` its
message name is prefixed like every other. Nothing announced for it yet.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#elements-another-runtime-serves)

## The job worker flavour of an ad-hoc subprocess is not served

Camunda 8 knows two ways of deciding which activities of an ad-hoc subprocess run. The one your model states,
through *Active elements collection*, is served like any other part of a process, see
[the BPMN model](Configuration#the-bpmn-model-for-camunda-8). The other one is not: where the element itself
carries a `zeebe:taskDefinition`, a worker has to fetch that job and complete it with a result naming the elements
to activate, round after round. A `@WorkflowTask` method has no way to say that, so VanillaBP opens no worker for
such an element.

A workflow which reached the element would stop there. The job the cluster activated is fetched by nothing and ends
in an incident once its retries are used up, and nothing later in the boot sees it, because the element produces no
task spec and no check misses a method.

So a BPMN process one of your `@WorkflowService` classes claims and which carries such an element does not deploy.
Your application does not start, and the message names the element, what it costs and the two ways out: let the
model name the activities and fill the aggregate attribute that expression reads, or leave the element to a runtime
which does serve it. Where a worker you run yourself serves it, `implemented-externally: true` for the element id
lets it pass. A process none of your classes claims earns one WARN per process instead and the boot goes on,
because that model reaches the cluster because of the file it sits in. An element carrying a
`zeebe:modelerTemplate` is silently left alone in both cases, because that is exactly what the Camunda AI agent is
and a connector runtime owns its job type.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#ad-hoc-subprocesses)

## A listener whose job type no method names needs a line where you claim the process

A `zeebe:taskListener` of a Camunda-managed user task and a `zeebe:executionListener` of any element both name a
job type, and VanillaBP serves such a listener where a `@WorkflowTask` method of yours names that job type, see
[the BPMN model](Configuration#the-bpmn-model-for-camunda-8). A listener no method names is served by nothing here.
The cluster creates its job the moment it reaches the listener, so a workflow stands inside the element until
something takes that job, with no incident and nothing in any log.

So a BPMN process one of your `@WorkflowService` classes claims and which carries such a listener does not deploy,
unless your configuration says that something else answers the job: `implemented-externally: true` for the task,
named by the job type or by the element id
([a task something else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves)).
The message which ends the boot prints that line. A process none of your classes claims keeps a WARN naming the
listener, for the reason every unclaimed process keeps one: that model reaches the cluster because of the file it
sits in.

The job type cannot say who answers it, which is why your configuration has to. A listener on a job element built
from an element template, a connector, is the one case the model says it for you: such an element belongs to the
runtime which owns it, and its listener is named in a WARN of its own. On a user task a template does not count,
because the Camunda Modeler sets one there to preset a form or an assignee.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#listeners-somebody-modelled)

## A user task a job worker serves is not accepted, and refused where you claim the process

Camunda 8 knows two kinds of user task. A Camunda-managed one carries `zeebe:userTask` and the cluster manages it,
and that is the one this adapter serves, see [the BPMN model](Configuration#the-bpmn-model-for-camunda-8). The other
kind has no `zeebe:userTask` and a job worker serves it, with a job of `io.camunda.zeebe:userTask`. VanillaBP 1
modelled exactly that up to its release 1.6.3 and read the task definition off the `formKey`. **This adapter does
not accept that shape.** A user task without `zeebe:userTask` is the same element to it whether or not it carries a
`formKey`, and whether or not some worker on the cluster would fetch the job: the model says a job worker serves the
task, and that is already the answer.

What the shape would cost you is why it is refused rather than left alone. A workflow which reaches such an element
stands there until the job's retries are used up, no notification arrives when the task is created or canceled, and
`completeUserTask` cannot complete it, because the id such a task hands out is a job key while the cluster expects a
user-task key.

So a BPMN process one of your `@WorkflowService` classes claims and which carries such an element does not deploy.
Your application does not start, and the message names the process, the elements, the shape each of them is modelled
in and the ways out. A process none of your classes claims is only named, in one WARN per process: that model
reaches the cluster because of the file it sits in, and whoever owns it may serve such a job with a worker of their
own.

One element carries the shape and is still none of this. Give the element a `zeebe:taskDefinition` naming the job
type of a worker of YOURS, and the check passes over it: the element is then yours to serve, so VanillaBP notifies
nobody about it and completes nothing of it, and it is no user task of VanillaBP's any more.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#task-processing)

## A job type written as an expression is refused where you claim the process

Camunda 8 lets your model write a FEEL expression where a name belongs, and a job type is one of
those places: the `type` of a `zeebe:taskDefinition` and the `type` of a listener you modelled may
both start with `=`. Neither of them may here, see
[the BPMN model](Configuration#the-bpmn-model-for-camunda-8).

A job type is the name a worker subscribes to. VanillaBP opens one worker per job type it reads out
of your model and subscribes exactly the string the model says, so an expression there leaves the
element to nobody. The cluster evaluates such a job type and creates the job under what the
expression yields, while the worker waits for the expression; and even where a place is one Camunda
does not evaluate, no `@WorkflowTask` method can be named after an expression. A workflow reaches
the element and stands there, and the job ends in an incident once its retries are used up.

So a BPMN process one of your `@WorkflowService` classes claims and which names a job type this way
does not deploy. Your application does not start, and the message names the attribute, the element
and the expression you typed, which is the expression as you typed it rather than the one
`use-prefix` composes out of it. A process none of your classes claims earns one WARN per process
instead, for the reason every unclaimed process keeps one: that model reaches the cluster because of
the file it sits in.

The two ways out are in the message. Write a job type which is a fixed name and a `@WorkflowTask`
method of that name, and let the method branch on the workflow aggregate it is handed where the work
differs from workflow to workflow, which is where the data your expression reads comes from anyway.
Or leave the element to the runtime which does serve it: give the ELEMENT a `zeebe:modelerTemplate`
and allow such elements, after which nothing here asks about its job type.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#a-job-type-has-to-be-a-name-not-an-expression)

## A form reference written as an expression is refused where you claim the process

Camunda 8 lets your model name the form of a user task by a FEEL expression, and the cluster evaluates it for each
workflow. Here the external form reference has to be a fixed name, see
[the BPMN model](Configuration#the-bpmn-model-for-camunda-8), because it IS the task definition of the user task:
your `@WorkflowTask` method is found by it, and the job type of the listeners which tell your application about the
task is built from it. An expression names no method.

So a BPMN process one of your `@WorkflowService` classes claims does not deploy where a user task names its form
this way. Your application does not start, and the message names the user task and the expression as you typed it.
A process none of your classes claims earns one WARN per process instead. Write a fixed name and a `@WorkflowTask`
method of that name. Where the form to show differs from workflow to workflow, model one user task per form behind
a gateway, or keep one name and let your task list choose the form from the data of the workflow.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#a-form-reference-has-to-be-a-name-as-well)

## A native image decodes gzip and deflate only

Apache HttpClient 5, which the adapter talks REST through, can decode zstd and brotli responses where those
libraries are on the classpath. In a native image they are not, and the adapter takes both decoders out of the image
deliberately: the absent libraries end the image build, because a native build resolves every type a reachable
method names. Adding `zstd-jni` or `brotli4j` to the application does not bring them back. Camunda serves its REST
API gzip-compressed, and the client asks the cluster for what it can decode, so this shows up as a slightly larger
response body and nothing else. On the JVM nothing changes.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#native-images)

## Compensation handlers run in no fixed order

BPMN asks for the reverse order here. Default compensation undoes the activities in the opposite order of
the one they ran in, and the specification spells that out down to the single sequence flow. This cluster
does not do it, and it was measured: a process with two completed activities, one compensation handler
each and one compensation throw event hands out both handler jobs together. Both handlers then run at the
same time, on two threads. Which one starts first changes from run to run, so where the undoing only works
in one order, the model has to draw that order.

Two handlers at once are also [two writers on one workflow aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#two-writers-on-one-aggregate),
and the deployment says so. The adapter reads the model for it and reports every compensation throw event
which starts more than one handler, next to the non-interrupting boundary event, the parallel or inclusive
gateway, the parallel multi-instance activity, the non-interrupting event subprocess and the ad-hoc
subprocess. Where the workflow aggregate of that process has no version attribute, the startup report names
the process, the throw event and the handlers. A throw event which undoes a single activity is not named,
because the workflow holds one token then.

Three more things were measured on the same cluster and are worth knowing before you model a long
undoing. A compensation handler is an ordinary job, so it is delivered the way every task is and a repeat
is answered from VanillaBP's delivery record rather than run again. A compensation throw event in a
calling process does not reach the handlers inside a called process, so undoing across a call activity is
something the caller has to model itself. And a multi-instance activity gets ONE handler for the whole
activity rather than one per iteration, which is what the specification says too: three sequential
iterations produced one handler job. Nothing announced.

## Each compensation handler runs in a transaction of its own

A compensation handler is a service task, and every service task is a job here. So each handler gets its
own transaction and its own retries, like any other task. Camunda 7 does the opposite: it runs all
handlers of a throw event in one transaction, and a failing handler makes all of them run again, see
[A compensation runs in one transaction](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#a-compensation-runs-in-one-transaction).

Measured on 2026-10-07 against `camunda/camunda:8.10.0`. The model books a hotel, charges a payment and
then undoes both, so one handler cancels the booking and the other refunds the payment. The refund threw on
its first attempt. It ran again after the retry backoff and then succeeded. The cancellation ran once, and
what it wrote stayed written. The workflow moved on once both handlers were done.

So write each handler so that it can stand alone. When the refund fails, the booking is already cancelled,
and nothing undoes that cancellation. A handler which only makes sense if another one also succeeded
needs that order drawn in the model.
[Details](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/README.md#ad-hoc-subprocesses)

## A standard loop is refused while deploying

Camunda 8 has no standard loop. An activity carrying `standardLoopCharacteristics`, the marker a modeller
draws to repeat one activity while a condition holds, deploys on the cluster without a word and then runs
exactly once. There is no error, no incident and no log line, measured on 8.8.39, 8.9.21 and 8.10.0-rc1.
Camunda 7 does the same, see its
[Deviations page](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Deviations#a-standard-loop-is-refused-while-deploying).

The adapter closes the gap. It refuses a model with a standard loop while deploying it, where a
`@WorkflowService` class claims the process, and the boot ends there. The message names the activity, the
BPMN process and the workflow module, and it names the two forms which do repeat an activity: a loop in the
sequence flow, or a multi-instance activity, where `@MultiInstanceElement`, `@MultiInstanceIndex` and
`@MultiInstanceTotal` work. A model which deployed in version 1 does not deploy any more, see
[the upgrade notes](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/UPGRADE.md#a-standard-loop-in-your-model-ends-the-boot).
A process nobody claims is somebody else's model. It gets a WARN with the same words, and the boot goes on.

A version the cluster already holds cannot be changed, so it is not refused. Where workflows still run on
such a version, the start logs a WARN naming the version, the activity and how many workflows are on it. A
version no workflow runs on any more is passed over.
