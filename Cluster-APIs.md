Some Camunda 8 setups unlock endpoints one by one. Whoever does that wants to know why an application needs each
of them. This page lists every call this adapter makes against a cluster, what it is for and when it happens.
Nothing else is called: the adapter uses the plain Java client `io.camunda:camunda-client-java` and no other route
into the cluster.

You cannot choose the transport per feature. Everything the engine itself executes goes over gRPC or REST,
depending on [`prefer-rest-over-grpc`](Configuration#connecting-to-a-cluster) (REST by default). The searches, the
user-task commands, the tenant check and reading a model are REST only, because Camunda 8 offers them only there.
Where a [tenant applies](Configuration#keeping-workflow-modules-apart), it is part of the worker subscriptions and of
the commands which create something.

1. [While the application starts](#while-the-application-starts)<br>
   What the adapter calls once per boot, and what each of those calls is for.
1. [While workflows run](#while-workflows-run)<br>
   The subscriptions and the commands which keep a workflow moving.
1. [What your code triggers](#what-your-code-triggers)<br>
   Which call each operation of the `ProcessService` becomes.
1. [What goes through the search API](#what-goes-through-the-search-api)<br>
   The reads which need a cluster the adapter can search, which is every cluster it serves.
1. [What the adapter never calls](#what-the-adapter-never-calls)<br>
   The endpoints you can leave locked.

## While the application starts

| What VanillaBP does | Client call | Cluster API | When |
|---|---|---|---|
| Wait until the cluster answers, before anything else of the start | `newTopologyRequest` | Topology | once per adapter id, repeated only while the cluster does not answer, see [`startup-wait`](Configuration#a-cluster-which-is-not-there-yet) |
| Deploy the BPMN files of a workflow module | `newDeployResourceCommand` | Deployment | once per workflow module holding executable BPMN |
| Verify the tenant exists before deploying into it | `newTenantGetRequest` | Tenant | once per tenant, only where a tenant applies |
| Subscribe a worker per task definition | `newWorker(...).open()` | Job activation | one per `@WorkflowTask` task definition |
| Subscribe the workers behind user-task lifecycle events, BPMS-initiated starts and the end of a workflow | `newWorker(...).open()` | Job activation | only for the models which use those features |

Job workers poll. They do not stream, and the adapter closes every worker when the application stops.

The health check asks the same topology question (`newTopologyRequest`) each time the health endpoint of your
application is asked, see [`health-timeout`](Configuration#what-an-operator-gets-to-see).

## While workflows run

These are the answers to a job the cluster handed out.

| What VanillaBP does | Client call | Cluster API | When |
|---|---|---|---|
| Report a task as done, pushing the shared aggregate values | `newCompleteCommand` | Job | end of every `@WorkflowTask` method which returned normally |
| Report a task as failed, so the cluster counts the modelled retries down and raises an incident, at once where the model writes none | `newFailCommand` | Job | the method threw, or its transaction did not commit |
| Raise a BPMN error | `newThrowErrorCommand` | Job | the method threw a `TaskException` |
| Keep the job locked while an asynchronous task waits for its `completeTask` | `newUpdateTimeoutCommand` | Job | asynchronous tasks only, see [`async-task-lock-renewal`](Configuration#timeouts-and-worker-settings) |
| Ask whether the ENGINE still holds the workflow whose other tasks are being looked at | `newModifyProcessInstanceCommand`, or `newAssignProcessInstanceBusinessIdCommand` where this adapter writes the business id | Process instance | once per workflow, before any of the questions below, see [`@TaskEvent CANCELED`](Deviations#taskevent-canceled-arrives-at-the-next-wake-up-of-the-workflow) |
| Ask whether one of the OTHER tasks of the same workflow is still there | `newUpdateTimeoutCommand` | Job | per record of a workflow the engine still holds, and never for a record naming a Camunda-managed user task |
| Ask whether one of the OTHER user tasks of the same workflow is still there | `newUpdateUserTaskCommand` | User task | only where [`probe-open-user-tasks`](Configuration#asking-about-open-user-tasks) says so, per Camunda-managed user task of a workflow the engine still holds |
| Activate a job with a lease, and carry its token on the answer | `withLease` on the worker, `withLeaseToken` on the answer | Job | from the 8.10 line on, where `job-lease` says so, and only for the workers which hold a job from the activation to the answer, see [a job somebody else holds](Configuration#a-job-somebody-else-holds) |

## What your code triggers

Everything here runs in phase two, dispatched by the transaction outbox after your transaction committed.

| What VanillaBP does | Client call | Cluster API | When |
|---|---|---|---|
| Start a workflow, carrying the aggregate's id as the business id where asked for | `newCreateInstanceCommand` | Process instance | `ProcessService#startWorkflow`, see [the aggregate's id as the business id](Configuration#the-aggregates-id-as-the-business-id) |
| Start a workflow through a message start event | `newPublishMessageCommand` | Message | `startWorkflowByMessage` |
| Correlate a message with a running workflow | `newPublishMessageCommand` | Message | `correlateMessage` |
| Send a signal | `newBroadcastSignalCommand` | Signal | `sendSignal` |
| Complete an asynchronous task | `newCompleteCommand` | Job | `completeTask` |
| Cancel an asynchronous task by a BPMN error | `newThrowErrorCommand` | Job | `cancelTask` |
| Complete a user task | `newCompleteUserTaskCommand` | User task | `completeUserTask` |
| Check that a task or user task still exists before the local transaction commits | `newUpdateTimeoutCommand`, `newUpdateUserTaskCommand` | Job, user task | before every complete or cancel, and for the awareness probe of a task |
| Ask the engine whether it holds a workflow, before the search is asked | `newModifyProcessInstanceCommand`, or `newAssignProcessInstanceBusinessIdCommand` where this adapter writes the business id | Process instance | wherever VanillaBP holds the cluster's own key of the workflow and something waits for the answer |
| Push a changed workflow aggregate | `newSetVariablesCommand` | Variable | `aggregateChanged` |

The existence checks change nothing in the workflow. The check for a user task is an update which carries only
the action `io.vanillabp:probe`. It does fire the task listeners a modeller attached to updating.

The action is the name the framework leaves behind. Whatever the cluster records about such an update, an operator
reads `io.vanillabp:probe` there and no changed attribute. So an update which changes nothing can at least be
traced back to its sender. Nobody has measured yet how much of it a user task's audit log keeps. Take a look
before you switch [`probe-open-user-tasks`](Configuration#asking-about-open-user-tasks) on for a workflow with many
user tasks.

The probe fires an `updating` listener job. VanillaBP reads the same pair on that job, the action and the empty
list of changed attributes, so it can close the job without your application hearing about it. This is also why
VanillaBP never probes a user task whose `updating` listener belongs to a worker which VanillaBP does not run. That
worker would see a real update. And a job nobody answers holds the task in state `UPDATING` for fifteen seconds,
while the cluster refuses to assign or complete it.

The question put to the engine changes nothing either, and for a stronger reason: the cluster REFUSES the command.
The modification names the element id `vanillabp-existence-probe`, which no model has. So a live instance answers
400, and a key the engine has forgotten answers 404. The refusal is the answer, and nothing is written. If a model
happens to carry that element id, the adapter finds it while deploying and the boot names it. No such question is
then asked about a workflow of that process.

The existence checks are not entirely without effect, though, and the effect is deliberate. Asking whether a job is
still there is an update of its timeout, so the probe RENEWS that job's lock. The cluster then waits the full lock
window again before it hands the job to another worker. That is harmless for what the probe is used for, because
the caller is about to complete or cancel exactly this task. And the adapter would have to do the same for an
asynchronous task anyway. What it means for an operator reading the cluster: a job whose lock keeps moving is not
necessarily being worked on. It may be a job somebody keeps asking about.

## What goes through the search API

The adapter needs a searchable cluster for these reads. They are also the reason it
[requires one](Deviations#the-cluster-has-to-be-one-the-adapter-can-search) instead of offering half of them. Whoever
unlocks endpoints in your setup needs the search API among them, for process instances, process definitions, jobs,
user tasks, element instances and incidents.

| What VanillaBP does | Client call | When |
|---|---|---|
| Find the workflow belonging to a workflow aggregate | `newProcessInstanceSearchRequest` | before an operation on an existing workflow and before re-dispatching a start whose outcome is unclear, where VanillaBP did not write down the start of that workflow or the cluster is shared by several adapter ids; and for the viewer |
| Find the scope a task runs in, so a pushed value does not leak into sibling branches | `newElementInstanceSearchRequest`, `newJobSearchRequest`, `newUserTaskSearchRequest`, `newUserTaskVariableSearchRequest` | `aggregateChanged` with a task id, unless the task runs directly in its process and VanillaBP wrote down its process instance when it handed you the task |
| Ask which versions of a process the cluster holds, deleted definitions excluded | `newProcessDefinitionSearchRequest` | version tags in `@WorkflowTask(version = ...)`, and the [check of older versions](Configuration#the-versions-this-cluster-still-holds) |
| Read the model of a version this application did not deploy | `newProcessDefinitionGetXmlRequest` | the same check, the judgements of what a held version starts on and forks into, and the viewer showing an older definition; the definition key it needs comes from the search above |
| Read elements and open incidents of a workflow | `newElementInstanceSearchRequest`, `newIncidentsByProcessInstanceSearchRequest` | the viewer's history |
| Find out whether a task was refused because its workflow is suspended | `newJobSearchRequest` or `newUserTaskGetRequest`, then `newProcessInstanceGetRequest` | only after the cluster refused a command about a task with `409`, and only from the 8.10 line on, see [A suspended workflow](A-suspended-workflow#how-the-adapter-finds-out) |

Before re-dispatching a start, the search counts only the instances of the aggregate whose `startDate` is at or after
the moment the start was planned. An aggregate may
[carry a second workflow](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#a-second-workflow-on-the-same-aggregate)
once its first one ended, and the first workflow must not count as the second. The `startDate` comes from the
cluster's clock and the moment from your application's clock. If the cluster's clock is behind by more than the
time between planning and dispatching, the start is sent again. Where the first attempt did create the workflow,
that is a duplicate. A workflow is never lost this way.

### Correlating a message searches, although correlating itself does not

Publishing a message is an engine command and needs no search. The search happens in the step before it. VanillaBP
first asks which BPMS holds the workflow of this aggregate. On Camunda 8 the only way to answer that is a search
for the process instance which carries the aggregate's ID as a variable. The business id of 8.9 and later does
not get around it, because searching by it reads the same index. The same probe runs before completing or canceling a
task and before the viewer reads anything.

For a workflow your application started, VanillaBP wrote down the process instance key at the start, and the probe
asks the engine by that key instead of searching. Then neither the correlation nor a push without a task id needs
the search API. It still searches on a cluster which several adapter ids of your application share, because there
a key does not say which adapter id the workflow belongs to.

So a setup which unlocked the message endpoint and left the search API locked correlates nothing. Where a message
never arrives, look there first. The adapter does not get that far, though. Before it deploys anything, it asks the
cluster whether it answers searches at all, and it refuses a cluster which does not.

What happens to all of these while the secondary storage is down or the exporter stands still is on
[When the read model fails](When-the-read-model-fails).

## What the adapter never calls

No instance is cancelled or migrated by this adapter, no decision is evaluated, no status request is sent beyond
the topology question above, and no variable is read back from the cluster: the workflow aggregate in your database is the state
VanillaBP works with. The one modification the adapter sends is the question above. The cluster refuses it, so it
changes nothing. A cluster which refuses everything not listed on this page runs a VanillaBP application without
any loss.
