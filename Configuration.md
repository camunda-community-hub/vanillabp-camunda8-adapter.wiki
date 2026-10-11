Two things have to fit for this adapter: its properties and your BPMN model. The first two sections
are what an application needs to run at all, the address of your cluster and the credentials for it.
Everything after them has a default which works, so read on when you have a reason.

Looking for a key you had in VanillaBP 1? It is not gone from the documentation, it lives in the migration guide of
the platform wiki: [Migrating from VanillaBP 1 to 2](https://github.com/vanillabp/adapter-platform-integration/wiki/Migrating-from-version-1#key-by-key).

1. [Connecting to a cluster](#connecting-to-a-cluster)<br>
   The address of your cluster and the transport the adapter talks to it over.
1. [Proving who you are](#proving-who-you-are)<br>
   The authentication modes a cluster offers, and which keys each of them needs.
1. [The BPMN model for Camunda 8](#the-bpmn-model-for-camunda-8)<br>
   What your model has to carry so this cluster wires it, what the adapter injects for you, and the
   listeners it serves only where you ask for it.
1. [The user task you were just told about](#the-user-task-you-were-just-told-about)<br>
   Why you may complete such a task right away, although the cluster has not finished creating it.
1. [Decision tables](#decision-tables)<br>
   How a business rule task finds the decision your module brought, and what the result looks like to your code.
1. [What reaches the cluster](#what-reaches-the-cluster)<br>
   The shared values as process variables, the variable the workflow's name lives in, and what a `@TaskParam` of
   your method reads back out of them. What the cluster makes of a value on the way in is a page of its own,
   [What becomes of a shared value](What-becomes-of-a-shared-value).
1. [Keeping workflow modules apart](#keeping-workflow-modules-apart)<br>
   What the three name-clash-avoidance modes deploy here, what multi-tenancy asks of your cluster,
   the one element where prefixing is not transparent, what a start says about a name the cluster
   already held, and when two workflow modules using one BPMN process id end the boot.
1. [How many handlers run at once](#how-many-handlers-run-at-once)<br>
   The execution slots of the worker pool, and what blocking one of them costs.
1. [Timeouts and worker settings](#timeouts-and-worker-settings)<br>
   Every timing key of the workers, what each one decides, and where a task-scoped value applies.
1. [Boot behavior](#boot-behavior)<br>
   What the adapter does with a cluster which cannot be searched, and with one which is not there yet.
1. [Several clusters side by side](#several-clusters-side-by-side)<br>
   Two adapter ids of this type in one application, and what two ids on one cluster cost.
1. [What an operator gets to see](#what-an-operator-gets-to-see)<br>
   The line a task nobody finds any more leaves behind, the outbox entry a refused start ends in, the meters
   this adapter adds and the health check which asks the cluster.
1. [The versions this cluster still holds](#the-versions-this-cluster-still-holds)<br>
   What the boot asks about older process versions, and how to stop it asking about the ones you retired.
1. [Native images](#native-images)<br>
   What the adapter registers for a native build, and what it costs.

## Connecting to a cluster

Each adapter instance is connected to a cluster through VanillaBP's canonical per-adapter configuration location
`vanillabp.adapters.<id>.*` (see
[Configure the adapters](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-adapters)).
The adapter ID identifies an adapter *instance*, and the same type may be configured several times with different
ids. That is the central migration scenario, e.g. an old on-prem cluster and a new SaaS cluster side by side.

| Property | Applies to | Required | Description |
|---|---|---|---|
| `vanillabp.adapters.<id>.type` | both | only if the id is not `camunda8` | must be `camunda8`; defaults to the adapter id |
| `vanillabp.adapters.<id>.mode` | both | no (default `self-managed`) | `self-managed` or `saas` |
| `vanillabp.adapters.<id>.rest-address` | self-managed | no (default: the local cluster, `http://localhost:8088` on 8.8, `http://localhost:8080` on 8.9 and 8.10) | REST API address, e.g. `http://camunda:8080` |
| `vanillabp.adapters.<id>.grpc-address` | self-managed | no (default: the local cluster, `http://localhost:26500`) | gRPC address, e.g. `http://camunda:26500` |
| `vanillabp.adapters.<id>.prefer-rest-over-grpc` | self-managed | no (default `true`) | use the REST API (recommended) or gRPC |
| `vanillabp.adapters.<id>.cluster-id` | saas | yes | SaaS cluster ID |
| `vanillabp.adapters.<id>.region` | saas | yes | SaaS region |
| `vanillabp.adapters.<id>.client-id` | saas | yes | OAuth client ID |
| `vanillabp.adapters.<id>.client-secret` | saas | yes | OAuth client secret |
| `vanillabp.adapters.<id>.accept-unscoped-identifiers` | both | no (default `false`) | states that your identifiers are unique across all workflow modules, which silences the WARN logged while the mode `none` applies |
| `vanillabp.adapters.<id>.tenant-id` | both | no | names the multi-tenancy tenant used by the mode `by-adapter` (default: the workflow module id). Configuring it while no level uses `by-adapter` fails the boot, because the deployment would ignore the name. It puts every workflow module into ONE tenant, so two modules bringing a BPMN process of the same id end the boot - see [keeping workflow modules apart](#keeping-workflow-modules-apart) |

Example (self-managed):

```yaml
vanillabp:
  prioritized-adapters:
    - myengine
  adapters:
    myengine:
      type: camunda8
      mode: self-managed
      job-lease: use
      rest-address: http://localhost:8080
```

## Proving who you are

A self-managed cluster with its authentication switched on is the normal case, not the exception. Everything this
adapter does travels that connection: the deployment at startup, the command which starts a workflow, the
activation request of every worker and the completion of every job. An adapter which sends no credentials reaches
such a cluster for none of it. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#10-authentication-belongs-to-the-connection-not-to-a-workflow)

The credentials of an adapter instance live in one block, `vanillabp.adapters.<id>.auth.*`. It has no per-module or
per-workflow level, because a credential belongs to the connection rather than to a workflow.

| Property | Scope | Default | What it decides |
|---|---|---|---|
| `auth.method` | adapter | detected from the keys which are set | `none`, `basic` or `oidc`. Leaving it out is fine for a configuration which names its credentials: a user name detects `basic`, a client id detects `oidc`, a SaaS adapter is `oidc` through its connection keys, and nothing at all is `none`. The adapter logs which one it picked next to the address, since an unnoticed `none` is exactly how a cluster stays unreachable without anybody being told |
| `auth.username` | adapter | none | the user of the method `basic`, the account the cluster knows |
| `auth.password` | adapter | none | its password |
| `auth.client-id` | adapter | the SaaS `client-id` | the OIDC client requesting the token. In SaaS mode the connection keys already are that client, so this is only for a setup which wants another one |
| `auth.client-secret` | adapter | the SaaS `client-secret` | the secret of that client |
| `auth.authorization-server-url` | adapter | Camunda's SaaS login endpoint | the token endpoint of your identity provider. Required for a self-managed adapter: without it the Camunda client points at `https://login.cloud.camunda.io/oauth/token/`, which no on-premises installation ever means, so the boot fails instead of letting the request go there |
| `auth.audience` | adapter | `zeebe.camunda.io` in SaaS mode | what the cluster expects to find in the token, `zeebe-api` in Camunda's own self-managed setups. Required for a self-managed adapter, because the token is issued for one audience and the cluster checks it |
| `auth.scope` | adapter | none | the scopes requested with the token, where the identity provider wants them |
| `auth.credentials-cache-path` | adapter | `${user.home}/.camunda/credentials` of the Camunda client | the file the client keeps fetched tokens in, so a restart reuses a token which is still valid. Point it at a writable path where the home directory is read-only, which is the usual container case |
| `auth.connect-timeout` | adapter | `PT5S` of the Camunda client | how long connecting to the identity provider may take. Size it against that server rather than against the cluster, since it is a different machine and often a slower one |
| `auth.read-timeout` | adapter | `PT5S` of the Camunda client | how long reading the token response may take, sized the same way |
| `auth.keystore-path` | adapter | none | the keystore holding the client certificate the IDENTITY PROVIDER asks for, not the cluster (see [transport security](#transport-security)) |
| `auth.keystore-password` | adapter | none | the password of that keystore |
| `auth.keystore-key-password` | adapter | none | the password of the key inside it, where it differs from the keystore's |
| `auth.truststore-path` | adapter | none | the truststore the identity provider's certificate is verified against, for a provider whose certificate the JVM does not know |
| `auth.truststore-password` | adapter | none | the password of that truststore |
| `auth.ca-certificate-path` | adapter | none | the certificate authority the CLUSTER's TLS certificate is verified against. Independent of the method, because a cluster may want TLS without wanting credentials |

Every path is checked while the application boots: a file which is not there fails the boot naming the key, rather
than failing much later on the first token request. On a container that catches the mount which was forgotten. Nothing about credentials reaches a log line, not even the length of
one, so a message about them names keys and never values.

### No credentials

```yaml
vanillabp:
  adapters:
    myengine:
      auth:
        method: none
```

This is what an adapter without an `auth` block does, and what every version before this one did. It works against
a cluster started with `CAMUNDA_SECURITY_AUTHENTICATION_UNPROTECTEDAPI=true`, which is a development setting.

Whether a cluster wants credentials can only be learned by asking it, so nothing about this can be checked while
the application boots. What happens instead is that the first refused request produces one message per adapter id,
naming the method in use and the YAML which would replace it.

### A user name and a password

```yaml
vanillabp:
  adapters:
    myengine:
      auth:
        method: basic
        username: demo
        password: demo
```

The cluster's own basic authentication, which Camunda offers for development and for installations without an
identity provider. It needs secondary storage on the cluster: the orchestration cluster refuses basic
authentication without it.

### An OIDC client

```yaml
vanillabp:
  adapters:
    myengine:
      auth:
        method: oidc
        client-id: my-application
        client-secret: ${CLIENT_SECRET}
        authorization-server-url: https://keycloak.internal/realms/camunda/protocol/openid-connect/token
        audience: zeebe-api
```

The Camunda client fetches the token, caches it in a file and refreshes it before it expires, so the adapter does
no token handling of its own.

A SaaS adapter is the same thing with two presets. Its `cluster-id`, `region`, `client-id` and `client-secret` keep
working unchanged and become the OIDC client, with Camunda's login endpoint as the authorization server and
`zeebe.camunda.io` as the audience. Everything else of the `auth` block applies to SaaS as well, which is how a
SaaS deployment reaches the credentials cache or the timeouts.

### Transport security

`auth.ca-certificate-path` names the certificate authority the cluster's TLS certificate is verified against, and
[`override-authority`](#timeouts-and-worker-settings) names the host the certificate is checked for where the
gateway answers under a different name. Both are independent of the method.

Client certificates for the CLUSTER connection are not among the methods, because the Camunda Java client cannot
send one: on none of the supported release lines does it offer a keystore for its own gRPC or REST connection,
neither through the builder, nor as a client property, nor as an environment variable. The keystore and truststore
keys of the `auth` block are the ones it does have, and they belong to the request against the identity provider.

### What the environment still decides

The Camunda client reads `CAMUNDA_*` variables and applies them over everything the application configured, and
this adapter keeps that switched on and [reports what it changed](#timeouts-and-worker-settings). Credentials are
one case with a twist, and it changes the behaviour of a deployment which relied on it.

`CAMUNDA_CLIENT_ID` with `CAMUNDA_CLIENT_SECRET`, and `CAMUNDA_BASIC_AUTH_USERNAME` with
`CAMUNDA_BASIC_AUTH_PASSWORD`, make the client build a credentials provider by itself, but only while the
application set none. Since this adapter sets one, those variables no longer decide HOW an adapter authenticates.
Where they belong to the method the configuration named they still overrule the configured value, so
`CAMUNDA_BASIC_AUTH_PASSWORD` still replaces the password of a `basic` adapter. What stopped is the other thing:
an adapter configured as `none` or `basic` is no longer turned into an OIDC client by two variables in its
environment.

The one exception keeps existing deployments running. An adapter which authenticates with `none` and finds
credentials in its environment sets no provider at all, so the client builds its own from those variables exactly
as before. The startup line says so, and moving the values into the `auth` block is what makes the configuration
describe the application again.

## The BPMN model for Camunda 8

Model with the [Camunda Modeler](https://camunda.com/download/modeler/) (Camunda 8 / *Cloud* diagrams) or
[Camunda Web Modeler](https://camunda.io). The BPMN elements Camunda 8 supports are documented in the
[Camunda 8 BPMN reference](https://docs.camunda.io/docs/components/modeler/bpmn/bpmn-coverage/). What VanillaBP
expects of the model [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#5-the-deployed-model-is-rewritten-so-the-cluster-can-do-what-an-embedded-engine-does-for-free):

| Element | What names the task definition | Notes |
|---|---|---|
| service, send, business-rule and script task | the **`zeebe:taskDefinition` type** | set *Task definition → Type* to the `@WorkflowTask` method's task definition, which defaults to the method name |
| user task | the **EXTERNAL form reference** of a Camunda-managed user task (`zeebe:userTask`) | the convention of VanillaBP 1 since its release 1.7.0, which is where the external reference replaced the older `formKey` of a job-worker user task; the adapter adds the lifecycle listeners itself, and a user task still modelled the older way is not accepted, see below. A user task of a process your application claims needs a `@WorkflowTask` method, as in VanillaBP 1, or `implemented-externally: true` where a task list works it off on purpose ([a task something else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves)); without either the boot ends with the line to add |
| message catch event, message boundary event, receive task | the message name | **no `zeebe:subscription` correlation key has to be modelled**, see below |
| message start event | the message name | `startWorkflowByMessage` publishes with an empty correlation key, and only a message which starts the process of the calling `ProcessService` is accepted, see below |
| ad-hoc subprocess | nothing your application owns | the element is not a task of yours and gets no `@WorkflowTask` method; the activities inside it carry their own task definitions and are wired like any other task, and which of them run is decided by `zeebe:adHoc activeElementsCollection`, see below |

Everything below is about a process one of your `@WorkflowService` classes claims. A process which only sits in the
same file, and which you marked with `vanillabp.workflow-modules.<module>.workflows.<process>.implemented-externally: true`,
is deployed as you modelled it: the adapter writes no listener, mapping or correlation key into it, opens no worker
for it and runs no check on it ([a process nobody claims](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-somebody-else-serves)).

- **A job type has to be a name, and your application says so at boot where it is an expression.** Camunda 8 lets
  you write a FEEL expression where a name belongs, and a job type is one of those places: the `type` of a
  `zeebe:taskDefinition` and the `type` of a listener you modelled may both start with `=`. Neither of them may
  here. A job type is the name a worker subscribes to, VanillaBP opens one worker per job type it reads out of
  your model, and it subscribes exactly the string the model says. The cluster evaluates such a job type and
  creates the job under what the expression yields, so the worker waits for a name no job ever carries; and for a
  place Camunda does not evaluate, no `@WorkflowTask` method can be named after an expression either. So a BPMN
  process which one of your `@WorkflowService` classes claims and which names a job type this way does not deploy,
  and the message names the attribute, the element and the expression you typed. Write a fixed name and a
  `@WorkflowTask` method of that name, and let the method branch on the workflow aggregate it is handed where the
  work differs from workflow to workflow. Where another runtime answers that job, give the ELEMENT a
  `zeebe:modelerTemplate` and allow such elements, see below: nothing here asks about its job type then. A BPMN
  process none of your classes claims is not looked at.
- **The form reference of a user task has to be a name as well, for the same reason.** The external form reference
  IS the task definition of a user task: your `@WorkflowTask` method is found by it, and the job type of the
  listeners which tell your application about the task is built from it. An expression is evaluated for each
  workflow, so it names no method. Measured against `camunda/camunda:8.10.0` before this was refused: without
  prefixes a method had to repeat the expression, `taskDefinition = "=whichForm"`, to be called at all, and under
  `use-prefix` the boot ended with a message about that method instead of your model. So a BPMN process one of your
  `@WorkflowService` classes claims does not deploy where a user task names its form by an expression, and the
  message names the user task and the expression you typed. Write a fixed name and a `@WorkflowTask` method of that
  name. Where the form to show differs from workflow to workflow, model one user task per form behind a gateway, or
  keep one name and let your task list choose the form from the data of the workflow. A BPMN process none of your
  classes claims is not looked at.
- **A user task the way version 1 modelled it is not accepted, and your application says so at boot.** Up to its
  release 1.6.3 VanillaBP modelled a user task as a plain BPMN user task carrying a `formKey`. A user task without
  `zeebe:userTask` is a user task a JOB WORKER serves, and this adapter takes a user task only where the cluster
  manages it. The shape of the element is the whole question: nothing asks whether some worker on your cluster
  would fetch the job, because your model already says who serves the task. What the shape would cost you is why
  it is refused rather than left alone. The cluster hands out a job of `io.camunda.zeebe:userTask` and this
  version opens no worker on that job type, so a workflow which reaches such an element stands there until the
  job's retries are used up, nothing tells your application about the task, and `completeUserTask` cannot answer
  it, because the id such a task hands out is a job key while the cluster expects a user-task key. So the
  deployment refuses a BPMN process which one of your `@WorkflowService` classes claims and which carries such an
  element. That class says your application stands in for the process. The message names the process, the
  elements, which of the two shapes each of them is, and the ways out: make the user task a Camunda-managed one
  whose external form reference names the task definition of your `@WorkflowTask` method, or take the element out
  of the model. Where a worker of your own serves the element, give it a `zeebe:taskDefinition` naming that
  worker's job type and the check passes over it: the element is then yours to serve rather than a user task of
  VanillaBP's, so nothing notifies you about it and nothing completes it. A BPMN process none of your classes
  claims is not looked at. The message says how many tasks are open on the elements right now. That number comes from the
  cluster's index: it counts the jobs of the element's job type which the index has not seen end yet, so it falls
  to zero as the tasks are worked off. The plain total of that search never did, because the index keeps a job
  after it is over. The number is near rather than exact, because an exporter feeds the index and the index runs
  behind the engine, so a task which finished a moment ago can still be counted and one which opened a moment ago
  can still be missing. A cluster which is not up yet costs you the number altogether, and the message says that
  instead of writing a zero. For a search which finds both shapes, look for `bpmn:userTask` elements whose
  extension elements hold no `zeebe:userTask`.
- **Message subscriptions are injected.** Camunda 8 correlates by a correlation key which the model has to point
  at, so at deployment the adapter injects the expression `=<aggregate-ID variable>` into every message
  subscription lacking one. An expression you modelled yourself stays untouched, which is why version-1 models
  deploy unchanged. Where you use
  [correlation ids](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation#correlation-ids-several-occurrences-of-the-same-message),
  model the expression explicitly: the id becomes the message's correlation key, and the injected default targets
  the aggregate ID. Without an id every occurrence of that message name waiting in the workflow subscribes with
  the same correlation key, the aggregate's ID, and the cluster decides which of them the published message
  reaches. Where more than one can wait at once, pass a correlation id rather than relying on that decision.
  The aggregate the injected expression points at is the aggregate of a process your application serves. A
  BPMN process none of your `@WorkflowService` classes claims has none, so nothing is injected there, and
  Camunda 8 accepts no message catch element whose message carries no `zeebe:subscription`: it rejects the
  whole file over it, the process you do serve included. Model the correlation key of that message yourself,
  or take `isExecutable` off a process nothing is meant to run. VanillaBP will not write a stand-in into a
  process it does not serve, and it leaves the message of the cluster to say what is missing. A process nothing serves whose message carries a correlation key deploys with the rest of the
  file, and what such a process costs you is written down
  [on the platform's page](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-in-the-file-which-nothing-serves).
- **Connectors are elements VanillaBP does not serve, and you have to say so.** An element the Camunda Modeler
  built from an ELEMENT TEMPLATE carries the attribute `zeebe:modelerTemplate`, and a connector is the most
  common kind of such an element. VanillaBP does not read that attribute unless
  `vanillabp.adapters.<id>.allow-connectors` says it should, because you write element templates for your own
  plain job-worker tasks as well and passing those over would leave a task your application serves without a
  worker. With the switch on, every element carrying the attribute AND a `zeebe:taskDefinition` is left to the
  runtime which owns it: no `@WorkflowTask` method is asked for, no worker is opened for its job type, and
  its job type is deployed as you wrote it whichever name-clash-avoidance mode you chose, because that type
  names a runtime somebody else deployed cluster-wide and never belonged to your workflow module. A Camunda-managed user task built from a template stays wired, unlike in VanillaBP 1:
  a template on a user task presets an assignee or a form and says nothing about who serves the task, so
  passing it over would only cost you its notifications and `completeUserTask`. Covered are the elements which
  carry a task definition, which is every OUTBOUND connector; an INBOUND connector on a start event or a catch
  event carries none and correlates through a message name instead, so this version treats it like any other
  message element and leaves it in your model as it is. What a connector costs you is a WARN on every boot, see
  [the property](#timeouts-and-worker-settings) and
  [what VanillaBP does not do for such an element](Deviations#an-element-another-runtime-serves-is-not-checked).
- **A listener you modelled is served only where you say so.** A `zeebe:taskListener` of a
  Camunda-managed user task and a `zeebe:executionListener` of any element both name a job type, and that
  job type is the task definition a `@WorkflowTask` method names, so nothing has to be rewritten for a
  method to find its listener. VanillaBP 1 served the task listener of a user task without saying so and
  never served an execution listener; this version serves both where
  `vanillabp.adapters.<id>.allow-listeners` says it should, and a model carrying such a listener does not
  start your application while that key is off. Served means a `@WorkflowTask` method of yours names the
  listener's job type, and named by its TASK DEFINITION: `@WorkflowTask(id = ...)` names the element, and
  one element may carry a task and a listener at once. The refusal is the point: without a method there is
  no worker for the job type, the cluster creates the job all the same, and the workflow stops right there
  with no incident and no message. **A listener whose job type no method of yours names does not deploy
  either, where one of your `@WorkflowService` classes claims the process.** That class says your
  application stands in for the process, and a job nothing answers is where that stops being true. Where
  such a job IS answered elsewhere, by a worker you run beside this application say, write
  `implemented-externally: true` for it in your configuration, named by the job type or by the element id
  ([a task something else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves)).
  A listener on a job element built from an element template, a connector, belongs to the runtime which
  owns the element and is named in a WARN instead; on a user task a template does not count, because the
  Camunda Modeler sets one there to preset a form or an assignee. A process none of your classes claims
  is not looked at. The key is settable per adapter, per workflow module and per workflow, the most
  specific configured value winning in both directions, see
  [the property](#timeouts-and-worker-settings). A job type starting with `io.vanillabp.` belongs to
  VanillaBP or to one of its extensions and is none of this: those listeners are served whatever you
  configure.<br>
  With the key on, one method serves one event of one element, and the event is in the wiring rather than in
  the method. A `@TaskEvent` parameter receives `CREATED` for every listener, whatever the listener's own
  event is, because `TaskEvent.Event` has no value for `creating`, `assigning`, `updating`, `completing` or
  `canceling`. Where a method has to tell two events apart, model two listeners with a job type each and
  write a method per job type, and let those methods name the job type: `@WorkflowTask(id = ...)` names the
  element and cannot tell two listeners of it apart. Two listeners of one element under ONE job type, and a
  method declaring `@TaskId`, each keep your application from starting with a message naming the element and
  the way out - a listener job is completed the moment your method returns, so its task can never stay open.
  `TaskException` has nothing to route either, since the cluster is inside a transition of its own while the
  listener job runs, and a method throwing it gets a message naming that instead of an incident which says
  nothing.<br>
  Two things are worth knowing before you model one. What your method may write into the process instance
  depends on the listener. An execution listener on `end` completes the way a task completes: what your
  method changed in the workflow aggregate reaches the instance, so a gateway behind the element decides on
  it. An execution listener on `start` writes nothing there, because the cluster would keep those values
  local to the element, where they hide the process variables of the same name and swallow what the
  element's own task writes under that name; model a task of the process where something has to be written.
  A task listener writes nothing either, because the cluster refuses a completion carrying variables and
  names its issue 23702 while doing so. In the latter two your application keeps the change and the cluster
  learns of it at the next real sync point of that workflow. The
  [Camunda 7 adapter](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration#listeners-somebody-modelled)
  writes in the engine's own transaction for every listener, which matters for a module meant to run on
  both. And under
  [`name-clash-avoidance: use-prefix`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided)
  a served listener's job type is prefixed with the workflow module id like every other task definition,
  because that is what it has become - unlike a connector's job type, or a listener's job type no method of
  yours names, which name something this application does not own. One placement is refused whatever the
  key says: a `start` execution listener on a start event, because the cluster refuses the whole file over
  it. Use `end` there, which is what VanillaBP attaches to a start event itself.
- **An ad-hoc subprocess runs the activities somebody picked, and who picked them is up to you.** The element
  holds activities without sequence flows between them, and *Active elements collection*
  (`zeebe:adHoc activeElementsCollection`) is a FEEL expression naming the ids of the ones to run. It is
  evaluated once, when the workflow enters the element. VanillaBP shares the attributes of your workflow
  aggregate with every command it sends and a collection travels as a list, so a `List<String>` attribute holding
  element ids is everything the model needs. Nothing else is required of you: the activities inside are ordinary
  tasks with ordinary `@WorkflowTask` methods behind them, and there is no method for the subprocess itself. Who
  filled that attribute is invisible to VanillaBP - a person answering a user task, a decision table the cluster
  evaluated and wrote into a variable, or a model provider. One thing the boot does say: activating more than one
  activity puts more than one token into your workflow, and two tokens are
  [two writers on one aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#two-writers-on-one-aggregate).
  The adapter therefore names the element among the sources of a second token, whichever flavour you model and
  however short the list looks, since the list is data rather than model. A workflow aggregate carrying a version
  attribute stays quiet; one without earns the warning of that check. The other flavour, where the element itself carries a `zeebe:taskDefinition` and a worker decides round
  by round which activities to activate, is
  [not served](Deviations#the-job-worker-flavour-of-an-ad-hoc-subprocess-is-not-served): a BPMN process one of
  your `@WorkflowService` classes claims and which carries such an element does not deploy, and one none of
  them claims earns a WARN. An element built from an element template is left alone there, which is what the
  Camunda AI agent is: a connector runtime fetches that job and VanillaBP serves the activities it picks as
  tools.
- **A correlation is checked against the MODELS before your transaction commits**, not against a subscription.
  The message name has to be declared by a BPMN model of the workflow module - and it does not matter which
  application version deployed that model: the check reads the models of the current deployment first and, where
  the name is not among them, the models the cluster holds for every BPMN process id the application declares,
  the old id of a
  [renamed process](https://github.com/vanillabp/adapter-platform-integration/wiki/Renaming-a-BPMN-process)
  included. So a workflow waiting for a message only its old model declares gets it, while a name NO model
  declares still fails where you called `correlateMessage`, which catches the typo and the message renamed in the
  model - after reading the cluster once more in that very call, so a version another node deployed moments ago
  counts. Reading the cluster happens once and is kept; where it cannot be read at all, the declared names are
  unknown rather than absent and the check stays silent. A missing SUBSCRIPTION is deliberately not an error: the
  cluster buffers a published message for its time-to-live, so a workflow reaching its catch event later still
  gets it. `sendSignal` carries no such check on this adapter.
- **A message passed to `startWorkflowByMessage` has to start the process of that `ProcessService`.** At boot,
  the adapter tells VanillaBP the names of the messages on the start events of each process it deploys. A message
  start event inside an event subprocess does not count, because it starts no workflow. VanillaBP then refuses a
  message which does not start the process of the calling `ProcessService` before your transaction commits, and
  the exception names the messages which do. VanillaBP 1 published the message, and any process which knew it
  started.

  This check is the only thing which stops such a start on Camunda 8. Publishing a message names no process, so
  the cluster starts every process whose start event waits for that message. Where one message start event of a
  process names its message by a FEEL expression (a name starting with `=`), the adapter cannot know the name at
  boot. It then says nothing about that process, VanillaBP does not check it, and the boot tells you so once.
- **A call activity used for decomposition passes the iteration on.** Where the called process is declared as a
  `secondaryBpmnProcesses` of the same workflow aggregate, a task in it is told the iterations its call activity
  sits in, `@MultiInstanceElement` and its siblings naming the BPMN id of the element in the CALLING process. The
  adapter writes `propagateAllParentVariables="true"` at such a call activity where your model says nothing about
  it, which is what that model already meant. A call activity of yours saying `false` is left alone, and the task
  in the called process then learns nothing: you switched the caller's context off, so the values never arrive.
  That includes the variable holding the aggregate's ID. Without it every job of the called process fails and ends in
  an incident, so a call activity saying `false` needs an input mapping of that variable, for example
  `<zeebe:input source="=id" target="id" />`. A called process with a workflow aggregate of its own learns nothing
  either, and neither does one whose `zeebe:calledElement processId` is an expression, since the deployment cannot
  say which process that is. Two processes calling the same process may not carry multi-instance elements whose ids
  differ only in characters a variable name cannot hold, such as `my-task` and `my.task`: both write one variable,
  so the task could be told a round which never ran. The boot ends naming both, and renaming one of them is the fix.
- **Expressions** (FEEL) in gateways, timers and multi-instance collections read process variables, so they see
  what the aggregate shares, see [below](#what-reaches-the-cluster). Model decisions as explicit boolean aggregate
  attributes rather than as raw data, see
  [Decoupling BPMN from the data model](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#decoupling-bpmn-from-the-data-model).
- **Versions** made of numbers work against any cluster: the cluster counts them upwards per process id and every
  activated job carries the version its instance runs on. A boundary of
  [`@WorkflowTask(version = ...)`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#versions-of-a-process)
  may also name the model's `zeebe:versionTag`, which the adapter reads by searching the cluster, see
  [The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).
- **Conditional start events do not exist in Camunda 8**, and a model carrying one is rejected by the cluster
  while deploying.
- **One task header is read**, `retryBackoff` on the element, which names the backoff of that one task,
  see [a backoff the model brings](#a-backoff-the-model-brings). Every other task header of your model is
  yours and the adapter ignores it.

## The user task you were just told about

VanillaBP hears about a Camunda-managed user task through a `creating` task listener it writes into your model,
and the cluster holds the task in state `CREATING` until that listener job is answered. Your `@WorkflowTask`
method runs inside that job. So you hold a valid task key at a moment when the cluster is still creating the
task, and you may complete it right there. There is nothing to wait for and nothing to catch.

Behind that, the cluster refuses every command against a task in state `CREATING` with HTTP `409`, which reads
like a task nobody has any more. The adapter reads it as what it is, which is a task the cluster holds. Your
transaction commits, and the completion is sent once the task has been created, a round trip or two later. Where
it takes longer than that, the completion waits in the outbox and arrives with its next attempt, so a slow
cluster costs you time and never the completion.

The same holds for a task your own modelled `updating` listener is holding in state `UPDATING`: it is a task the
cluster has, and the adapter treats it as one.

## Decision tables

Put the `.dmn` files of your workflow module next to its BPMN files, below
`<module>/processes/<adapter id>`, and the boot deploys them with the processes: one `DeployResourceCommand`, one
tenant, one version step for process and decision together. Nothing has to be deployed by hand, and no property
switches it on.

A business rule task then names the decision it calls:

```xml
<bpmn:businessRuleTask id="rate">
  <bpmn:extensionElements>
    <zeebe:calledDecision decisionId="creditRating" resultVariable="rating" />
  </bpmn:extensionElements>
</bpmn:businessRuleTask>
```

The cluster evaluates it, so no `@WorkflowTask` method is expected for that task - a business rule task carrying a
`zeebe:taskDefinition` instead is an ordinary VanillaBP task and is wired like a service task.

What comes back is a variable of the workflow, and reading it in Java needs no DMN knowledge: an input mapping on
the following task and a `@TaskParam` parameter.

```xml
<bpmn:serviceTask id="record">
  <bpmn:extensionElements>
    <zeebe:taskDefinition type="recordRating" />
    <zeebe:ioMapping>
      <zeebe:input source="=rating" target="rating" />
    </zeebe:ioMapping>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

```java
@WorkflowTask(taskDefinition = "recordRating")
public void recordRating(
    final Order order,
    @TaskParam("rating") final String rating) {

  order.setRating(rating);

}
```

Where the decision only steers the model, a gateway condition reads the variable and no Java code is involved.

Under
[`name-clash-avoidance: use-prefix`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided)
the decision ids of your files are rewritten like the process ids, and the `decisionId` of the tasks calling them
is rewritten with them, so both keep naming the same decision. A `decisionId` given as a FEEL expression stays
untouched, and a task pointing at a decision your module does NOT deploy breaks under that mode: the reference is
renamed here, the decision in the cluster is not. Deploy the decision with the module, or stay with the tenant
isolation of `by-adapter`.

The id of every decision you deploy is also one of the names the start checks, so two workflow modules of yours
bringing a decision of the same id get a WARN naming both of them, and a decision id the cluster already held is
reported as well, see
[a name the cluster already held](#a-name-the-cluster-already-held).

## What reaches the cluster

A FEEL expression can only see what VanillaBP pushed as a process variable, so the default of this adapter is that
**everything is shared** unless you exclude it with `@NoSyncWithBPMS` (see
[workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)). [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#1-a-command-carries-the-shared-aggregate-values-and-the-aggregate-id-variable-nothing-else)

The shared attributes are pushed whenever the adapter talks to the cluster on behalf of a workflow: starting a
workflow (also by message), **completing a job at the end of a `@WorkflowTask` method** (a `TaskException` becoming
a BPMN error included), completing or canceling an asynchronous task, completing a user task and correlating a
message. The push at the end of a `@WorkflowTask` is what makes a gateway directly behind a service task work, since
it evaluates the values that method produced. User-task lifecycle listener jobs push nothing: they only gate a
transition of a user task that stays in the cluster, and the aggregate state reaches the cluster at the completion
of that user task.

`ProcessService#aggregateChanged(aggregate)` pushes on its own, for the process instance respectively for the scope
a task runs in. A called instance gets a copy of its caller's variables when the call activity starts it, and nothing
the caller is told later. So `aggregateChanged(aggregate)` also writes into every running called instance which
carries the aggregate's ID, and a gateway in a called process decides on the pushed values as well. It finds those
instances through the cluster's search, so a called instance the search does not show yet keeps the values of its
call. Camunda 8 addresses variables by keys only, so the adapter has to locate the workflow first, which
is one of the reasons it requires a cluster it can search, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).

Independent of the annotations, the **workflow aggregate's ID is always written** as a process variable named after
the aggregate's ID attribute. That variable is how VanillaBP finds the workflow again, on every release line and
whatever the business id below says, and it is always written as a string. Worth knowing when you search for instances yourself: the cluster
stores variables as JSON and compares against that JSON, so `{"name":"id","value":"\"4711\""}` finds the instance
and `"4711"` without the quotes finds nothing.

Nobody but your application picks that value. It is the id of the workflow aggregate, your code assigns it, and
the cluster only keeps it. So the value you search an instance by is the id your application knows the workflow
by. What VanillaBP makes of a name it finds in that variable is the platform's rule and is written down there:
[Starting workflows](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#how-vanillabp-tells-the-two-apart).

What the cluster makes of each of those values, the decimal place it drops and the whole number it refuses, is
[What becomes of a shared value](What-becomes-of-a-shared-value).

### The aggregate's id as the business id

From cluster 8.9 on a process instance carries a **business id**, and this adapter can write the workflow
aggregate's id into it:

```yaml
vanillabp:
  adapters:
    c8:
      aggregate-id-as-business-id: true    # default: false
```

It is there for you to read. Operate shows the business id where you look first, and the variable above is two
clicks further away, so tracing a workflow back to its aggregate gets shorter. Nothing else changes: VanillaBP
keeps finding a workflow by the variable and never reads this field back, and searching by business id reads the
same index as every other search, so it is no shortcut either.

Off by default, because the field is yours until this adapter takes it. Assigning a business id is single and
irreversible, so an installation which wants its own value there would lose it without being asked. Three more
things follow from that:

- the id is written when the workflow is CREATED and never assigned afterwards, so a workflow somebody else
  started keeps whatever business id it has;
- an aggregate id longer than the cluster's limit of 256 characters is **cut** to that length rather than
  refused. Nothing reads it back, and refusing at the start of a workflow would be the worst place for a refusal.
  The boot says so once, and nothing is written per started workflow;
- on the 8.8 line the field does not exist - a create carrying one is answered with `400` - so the key is
  accepted there, nothing is sent, and the boot says so in one line. One configuration serves an application on
  either line.

### What a `@TaskParam` receives

Binding a value to the type your method declared is VanillaBP's job, not this adapter's. The adapter hands over
what the job carries and converts nothing. Which types a `@TaskParam` may be declared as, and when a value is
refused instead of converted, is written down once, in the section *What a `@TaskParam` may be declared as* of
[`migration-adapter/README.md`](https://github.com/vanillabp/adapter-platform-integration/blob/main/migration-adapter/README.md)
in `adapter-platform-integration`.

What this page adds is which value your method is given in the first place, because Camunda 8 answers that
differently from the other engines VanillaBP serves.

The cluster holds JSON. A decimal comes back as a `Double` and a whole number as a `Long`, whatever your
aggregate shared, and no value a job carries is ever a `BigDecimal`, a `BigInteger` or a `Float`. Declaring one of
those types still works, VanillaBP converting the `Double` the cluster returned into it. What shows the difference
is `@TaskParam Object`, which hands your method the class the cluster returned: the same model on Camunda 7 gives
you a `BigDecimal` where this one gives you a `Double`.

The scale of a decimal is gone. An aggregate sharing `120.50` reads back as `120.5`, on every route and
whatever `ObjectMapper` you configure. The broker keeps its variables as MessagePack, and MessagePack has no
decimal type, so the scale is dropped before this adapter ever sees the value. Where the number of decimal places
carries meaning of its own, share the value as a `String`, and read
[What becomes of a shared value](What-becomes-of-a-shared-value) for what else the way out changes.

A task without a `zeebe:ioMapping` still gets the value. Zeebe resolves a job's variables up the scope
hierarchy, so a `@TaskParam` finds a process variable wherever its task sits, on a branch of a parallel gateway or
inside a subprocess. The same model on Camunda 7 hands your method `null` as soon as the task does not stand
straight in the process, that engine reading the task's own scope. Worth knowing when you port a model between the
two, because no message of either adapter names it.

A value your type cannot hold fails the job before it becomes an incident. VanillaBP refuses a conversion
which would change the number rather than cutting it down silently, so your method is never entered and the
delivery fails. The cluster hands the job out again, its retries not knowing that the next attempt will read the
same, and only the last one raises the incident. The message is in the job's `errorMessage`, in the incident of
type `JOB_NO_RETRIES`, and in this adapter's WARN log, which is the one carrying the stack trace. Until then you
wait `retry-backoff` per attempt (`PT10S` by default, see [Timeouts and worker settings](#timeouts-and-worker-settings)),
so lower it for a process whose incidents you want to see quickly.

Five pairs and four refusals, measured on 2026-09-16 against a `camunda/camunda:8.9.19` cluster with one partition
and secondary storage in the RDBMS mode of the 8.9 line:

| your model maps in | your method declares | what happens |
| --- | --- | --- |
| `=total`, a shared `BigDecimal` of `120.50` | `Double` | `120.5` |
| `=total` | `BigDecimal` | `120.5`, converted from the `Double` the cluster returned |
| `=total` | `int` | refused, naming the `120` your parameter would have held |
| `=rate`, a shared `Float` of `0.1f` | `Double` | `0.1` |
| `=count`, a shared `Long` of `3000000000` | `long` | `3000000000` |
| `=count` | `int` | refused, naming the `-1294967296` your parameter would have held |
| `=huge`, a shared `BigInteger` of `9007199254740993` | `long` | `9007199254740993` |
| `=huge` | `Double` | refused, naming the `9.007199254740992E15` your parameter would have held |
| `=string(total)`, the text of the decimal | `int` | refused the same way, the text of a number being a number |

The nine rows run in every build of this adapter against a cluster. The two paragraphs about `@TaskParam Object`
and about the missing input mapping come from that measurement and from nothing else, so read them as what a
cluster of this line did, not as a promise it will keep.

## Keeping workflow modules apart

On startup the BPMN resources of each workflow module are deployed in a single deploy command per module. Which
scope they land in is decided by the
[name-clash-avoidance mode](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided) [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#2-workflow-modules-are-kept-apart-by-scoping-the-identifiers):

| Mode | Deployment | Job workers |
|---|---|---|
| `by-adapter` (default) | into a **tenant named after the workflow module**, the version-1 behavior. `vanillabp.adapters.<id>.tenant-id` overrides the name (one tenant for several modules) | subscribe for that tenant |
| `use-prefix` | into the **default tenant**, with prefixed identifiers instead: process ids, message names, error codes, signal/escalation names, **job types and the user-task form reference** (the latter two additionally scoped by their BPMN process) | subscribe for the prefixed job types |
| `none` | into the default tenant, nothing prefixed, so your identifiers have to be unique across modules | subscribe for the plain job types |

Prefixing is what makes tenants avoidable, which matters because Camunda licenses per tenant. It is transparent:
your BPMN, your business code and your configuration keep the plain identifiers, and the adapter translates at every
boundary (starting a workflow, correlating a message, throwing a BPMN error, delivering a job, the viewer API). Where
you wrote a name as a FEEL expression instead, the prefix goes INSIDE the expression, see
[a name written as an expression](#a-name-written-as-an-expression).

**A cluster without multi-tenancy rejects tenant ids.** The default `by-adapter` is version 1's behavior, so an
application upgrading without touching its configuration keeps addressing the workflows it started before. It asks
something of the cluster in return: a tenant id other than `<default>` needs multi-tenancy enabled AND the tenant
present, and a cluster started from the stock image has multi-tenancy switched off. The adapter looks the tenant up
before deploying and turns both cases into a boot failure naming the properties to change rather than the engine's
raw rejection:

```
Camunda 8 adapter 'camunda8' would deploy workflow module 'loan-approval' into the tenant 'loan-approval', but
MULTI-TENANCY IS DISABLED on this cluster ... A tenant per workflow module is what 'name-clash-avoidance:
by-adapter' means, and that is the DEFAULT ... Either enable multi-tenancy on the cluster, or keep the workflow
modules apart without tenants:
  vanillabp.adapters.camunda8.name-clash-avoidance: use-prefix   # VanillaBP prefixes the identifiers with the workflow module id
  vanillabp.adapters.camunda8.name-clash-avoidance: none         # your identifiers are unique across all workflow modules already
```

On a cluster without multi-tenancy, `use-prefix` is the mode which keeps modules apart, and `none` is the honest
answer of an application whose identifiers are unique anyway (version 1's `use-tenants: false`).

Since `none` keeps nothing apart, the adapter logs a **WARN per workflow module** as long as it applies, naming what
Camunda 8 offers instead:

```
Workflow module 'loan-approval' is deployed to Camunda 8 (adapter 'camunda8') with name-clash-avoidance 'none'.
Its identifiers reach the cluster as they are - ...
  vanillabp.adapters.camunda8.name-clash-avoidance: use-prefix   # VanillaBP prefixes the identifiers, no tenant needed
  vanillabp.adapters.camunda8.name-clash-avoidance: by-adapter   # a tenant per workflow module - only on a cluster with multi-tenancy enabled
A third option is a Camunda 8 cluster per workflow module, configured as one adapter id per cluster. ...
```

An application whose identifiers are unique across all of its workflow modules, the usual case for a single module,
can choose `none` and say so once:

```yaml
vanillabp:
  adapters:
    camunda8:
      accept-unscoped-identifiers: true   # yes: unique across all workflow modules
```

The warning is then gone (a DEBUG line remains). This is an acknowledgement, not a log-level setting: with a wrong
one, two workflow modules address the very same processes and jobs and nothing says so any more.

### A name written as an expression

`use-prefix` is transparent here as well, and it takes a detour to stay that way. Where your model writes a plain
name, the adapter rewrites it together with whatever it points at. Where your model writes a FEEL expression
instead, the prefix cannot go in front of the expression, so it goes INSIDE it:

```xml
<!-- what you model -->
<zeebe:calledElement processId="=whichProcess" />

<!-- what is deployed in workflow module 'loan-approval' -->
<zeebe:calledElement processId="=&quot;loan-approval__&quot; + string(whichProcess)" />
```

Your expression keeps yielding the plain id your own model declares. There is nothing to change in your model and
nothing to change in your code, which is the point: the same model runs on a BPMS which needs no prefix at all.

The reason for the detour is that a FEEL expression takes up the whole attribute. A prefix written in front of it
becomes part of the expression's text rather than part of the id it yields, and `loan-approval__=whichProcess`
names no process and parses as no expression either.

**It holds at every place this mode prefixes**, not only at a call activity: the `processId` of a
`zeebe:calledElement`, the `decisionId` of a `zeebe:calledDecision`, a `bpmn:message` or `bpmn:signal` name, a
`bpmn:error` or `bpmn:escalation` code, a `zeebe:taskDefinition` type, the external form reference of a user task
and the job type of a listener VanillaBP serves. One rule decides all of them: does the value start with `=`? A job
type is scoped by its BPMN process as well, so its frame carries the longer prefix:

```xml
<!-- in BPMN process 'LoanApproval' of workflow module 'loan-approval' -->
<zeebe:taskDefinition type="=&quot;loan-approval__LoanApproval__&quot; + string(whichOne)" />
```

A job type written as an expression only gets that far in a BPMN process none of your `@WorkflowService`
classes claims. In a process they claim it does not deploy, and your boot says so, which is
[the BPMN model for Camunda 8](#the-bpmn-model-for-camunda-8).
The external form reference of a user task is treated the same way: in a process your classes claim, an
expression there does not deploy either.

The rule is not asked whether Camunda 8 evaluates an expression at that place today. Such a list would age with
every Camunda release, while the rule cannot be wrong: where no expression is evaluated, a value of yours starting
with `=` does not appear, and where Camunda learns to evaluate one, nothing changes for you.

**One model does not boot: an expression which composes the prefix itself**, at any of those places. It would be
given a second one, the cluster would be asked for `loan-approval__loan-approval__PaymentHandling`, and whatever
reads that name would fail the moment a workflow reached the element. The boot ends instead and names the file, the
element, the attribute and the expression to take the prefix out of.

What the rewrite costs you is worth knowing before you read a message about it. Camunda 8 parses the FEEL of a
model while it deploys it, so a syntax error in your own part refuses the deployment, and the cluster's answer
quotes the whole framed expression and counts its column from the opening quote rather than from your text:

```
- ERROR: failed to parse expression '"loan-approval__" + string(whichProcess +)': Expected (binaryComparison |
  between | instanceOf | in | "and" | "or" | end-of-input):1:27, found "(whichProc"
```

Without the frame the same error reads `:1:14`. A refused deployment of a prefixed workflow module therefore says
what such a quote includes and names the elements it can be about. The same frame shows up where your expression
yields `null`, together with the name of the variable it could not read:

```
Expected result of the expression '"loan-approval__" + string(whichProcess)' to be 'STRING', but was 'NULL'.
The evaluation reported the following warnings:
[NO_VARIABLE_FOUND] No variable found with name 'whichProcess'
[INVALID_TYPE] Can't add 'null' to '"loan-approval__"'
```

That second message is why the prefix is joined with `+` rather than with `string join`: `string join` swallows the
`null` and the cluster then asks for the bare prefix, naming neither the variable nor what was missing.

Under `by-adapter` and `none` no id carries a prefix, so nothing is rewritten and nothing is said.

#### What such a call activity tells the process it reaches

A call activity used for decomposition is an embedded subprocess which happens to live in another file, so a task
in the called process runs in the iterations of the call activity and is told about them. That holds here too,
although the adapter cannot see which process the expression names.

The reason it holds is that the iterations are the CALLER's model knowledge, and that model is complete while your
application starts. So the adapter writes it down. While deploying, such a call activity gets one more input
mapping, which appends one entry to the process variable `vanillabpMiParents`: the calling process, and the
multi-instance elements around the call activity, outermost first. Each of them carries the BPMN element id, the
index, the total and the item. A call activity which is multi-instance itself is one of those elements. Your
`@MultiInstanceElement`, `@MultiInstanceIndex` and `@MultiInstanceTotal` are answered from it, and nothing in the
called process says where the answer came from.

```json
[ { "process": "loan-approval__OrderProcess",
    "levels": [ { "element": "PerGroup", "index": 1, "total": 2, "item": "g1" },
                { "element": "CallCheck", "index": 2, "total": 3, "item": "p2" } ] } ]
```

A second such call activity further down appends its own entry, so a chain several processes long works. The values
are in the entry rather than named by it, because a worker's fetch list is fixed when the worker opens: it cannot
read the variable, look inside and then ask for the names it finds there.

A call activity saying `propagateAllParentVariables="false"` is told nothing of this. You switched the caller's
context off on purpose there, so a task in the called process reports no iteration, the same as with a statically
named call.

A call which reaches a process of ANOTHER workflow module reports no iteration either. The adapter never saw that
caller's model, so it does not know what the entry means and drops it rather than guessing. The same happens where
the called process works on a workflow aggregate of its own, which is not decomposition but a business case of its
own. A DEBUG line names the caller in both cases.

Leave the name `vanillabpMiParents` alone in your own models and code. Nothing stops you from writing it: a start
variable, an output mapping or an attribute of your workflow aggregate can all carry that name, and the cluster
does not object. What it costs is the chain. Where the value is a text, the cluster's `append` results in `null`
and every iteration below that point is gone, with no incident anywhere. Where it is a list of your own entries,
the adapter leaves those entries out and keeps its own. Nothing of this reaches your `@WorkflowTask` as an
exception, and a task then reports no iteration rather than a wrong one. An input mapping of that name is refused
while deploying, which is the one case the adapter can see.

The variable counts against the cluster's message size limit, and the adapter cannot catch that: it arrives as an
incident on the call activity rather than as a refused deployment. There is a lot of room. Three levels carrying
1 KB items cost about 3.3 KB, while the limit bites somewhere above a megabyte of chain. What gets expensive is the
ITEM and not the depth, so let your `inputCollection` hold identifiers rather than objects - which is what it
should hold anyway, since the collection itself travels to the cluster.

### Two workflow modules with the same BPMN process id

Two of your workflow modules may use the same BPMN process id as long as the cluster keeps the two modules apart.
Where nothing does, the cluster holds one definition under that id and loses the other, so one of the two modules
runs on a model nobody deployed, and which of them it is, is the cluster's decision. The boot therefore ends, while
the SECOND of the two modules deploys:

```
Two BPMN processes deployed to adapter 'camunda8' reach the BPMS under the SAME identifier! The BPMS keeps one
definition under that identifier and loses the other, so one of the two workflow modules would run on a model
nobody deployed.
What collides:
  - BPMN process 'Approval' of workflow module 'loan-approval' (mode 'by-adapter', nothing is configured, so
    the default of adapter 'camunda8' applies) and BPMN process 'Approval' of workflow module 'risk-assessment'
    (mode 'by-adapter', ...) both reach the BPMS as 'Approval'
What to change:
  - where the mode is 'by-adapter': adapter 'camunda8' says its BPMS would deploy workflow module 'loan-approval'
    and workflow module 'risk-assessment' into ONE scope, so its isolation separates nothing here. Give the two
    modules scopes of their own ... - or switch to 'vanillabp.adapters.camunda8.name-clash-avoidance: use-prefix'
```

The mode decides whether the two ids meet at all, so the configurations which end this way are these:

| Mode | Two modules, one process id |
|---|---|
| `by-adapter` without `tenant-id` | each module is deployed into a tenant named after it, so the two never meet |
| `by-adapter` with `tenant-id` | every module lands in that one tenant, so the boot ends |
| `use-prefix` | the module id is part of the id the cluster sees, so the two never meet |
| `none` | nothing is scoped, so the boot ends - this is the mode a cluster without multi-tenancy leaves you with |

What the adapter answers the core here is the tenant each of the two modules would really be deployed to, and the
two are compared. No tenant at all is a scope like any other: two modules in the `<default>` tenant are in the
SAME scope, while one of them against a module with a tenant is separated. On a cluster without multi-tenancy the
`<default>` tenant is all there is, so nothing separates anybody there, which is the truth about that cluster.

The message offers a tenant per workflow module as a way out. On Camunda 8 `tenant-id` is an adapter-wide key, so
the line to write is not a tenant for one module: either drop the adapter-wide name, which gives every module a
tenant named after it, or rename the BPMN process in one of the two modules, or switch to `use-prefix`.

### A name the cluster already held

The modes above keep YOUR workflow modules apart. They say nothing about a name which was in the cluster before
your deployment arrived, and that one is just as real: another application's process id, a decision somebody
deployed years ago. Both deployments succeed and the cluster decides on its own which definition a start reaches,
so the adapter asks it while each workflow module deploys and one WARN per module lists what came back.

```
Adapter 'camunda8' asked its BPMS which identifiers of workflow module 'loan-approval' it already holds, and got 1
of them back. Both sides deploy the same name, so the BPMS alone decides which of them a start or a message
reaches. ...
  - BPMN process id 'LoanApproval', which the BPMS sees unchanged (mode 'none', vanillabp.adapters.camunda8.name-clash-avoidance),
    is already held by a process definition the cluster deployed from 'another-application.bpmn' (version 4,
    definition key 2251799813685249). VanillaBP cannot tell this from an earlier deployment of this application, so
    this line may be harmless
```

What can be asked about is a BPMN process id and a DMN decision id, because the cluster keeps a searchable record
of both. A message name, a signal name, an error code, an escalation code and a job type have no such record, so
nothing is said about them and the silence means "not asked" rather than "nothing found".

The last sentence of the line is the important one. A cluster records no owner of a definition, so what the adapter
compares is the resource your deployment was recorded under: a definition from one of your own files is yours,
every version of it included, and stays out of the report. What that cannot separate is a file of yours which you
have since RENAMED, and a file of somebody else which happens to carry a name you use too. The version and the
definition key in the line are what you look the definition up by, and deleting a definition of your own which you
do not want to hear about again ends the line for good.

A finding under the mode `none` is the one to read twice. Nothing is prefixed and no tenant separates anybody, so a
second application on the same cluster really does share the name. The ways out are the two modes above or a name
nobody else uses.

**What a shared job type costs when a job reaches the wrong application.** A worker subscribes to a job type
cluster-wide, so where two applications share one, the cluster hands each job to whichever of them asks first. The
application which gets it reads the workflow aggregate id out of the job and looks it up in its own database. It
finds nothing, and the delivery is refused.

The refusal is loud on purpose. The job is failed, and a user-task listener job is failed with no retries left, so
the cluster raises an incident at the first delivery and the user task stands in `CREATING` or `CANCELING` until an
operator resolves it. VanillaBP does not quietly hand the job back so that the delivery costs the owning
application nothing, because then nobody would ever learn that two applications share this cluster and take each
other's work. The work itself is safe. The cluster still holds the task, and the application which owns the
workflow has lost none of it.

The incident is written for whoever finds it. It names the workflow aggregate the cluster asked for, the adapter,
the task, the BPMN process, the workflow module and the workflow. With these you can look the workflow up in the
other application. Then it says which of two situations this is. Either the workflow belongs to another application
on this cluster, or it belonged to this one and its workflow aggregate was deleted while the workflow was still
running. The delivery log keeps a row for the start of every workflow this application starts, and the message
follows that row:

- The row names this workflow. So this application started it, and the message says that the workflow aggregate
  was deleted.
- There is no row. So most likely another application owns the workflow, and the message says this first. A
  workflow which started before VanillaBP 2, or longer ago than `vanillabp.delivery.workflow-start-retention`, has
  no row either, so the message names the other situation as well.
- Nothing can be read: there is no delivery log, the delivery names no workflow, or the row names another workflow.
  Then the message names both situations and claims neither.

Where the message names another application, it also names the property key which keeps the two apart. The key is
spelled for the workflow module and the adapter of that delivery. This is the message for a job of another
application, the case with no row:

```
io.vanillabp.integration.adapter.spi.workflowtask.DeliveryOfAnUnknownWorkflowException: This application was given
a task of a workflow it does not own. The BPMS named the workflow aggregate 'b3f1c2a4-1' of class
'com.example.LoanApproval', and no workflow aggregate of that ID is stored here.
Delivered by adapter 'camunda8': task 'assessRisk' of BPMN process 'LoanApproval', workflow module 'loan-approval',
workflow '2251799813685249'.
This application has no record of starting this workflow, so most likely another application shares this BPMS and
owns this workflow. Its task reached this application because both deploy this BPMN process under the same name and
nothing keeps the two apart. Look for the workflow in that application. How to separate them depends on the BPMS:
give each application an isolation of its own where the BPMS has one, a tenant for example, or let VanillaBP prefix
the identifiers of one of them with
'vanillabp.workflow-modules.loan-approval.adapters.camunda8.name-clash-avoidance: use-prefix'.
There is one other reading. The record of a start is kept for 'vanillabp.delivery.workflow-start-retention' and
does not exist for a workflow which started before VanillaBP 2. If this workflow is that old, this application may
have owned it, and the workflow aggregate was deleted while the workflow was still running. A workflow aggregate
belongs to its workflow and has to live as long as the workflow does.
Nothing was processed and nothing was completed, so the BPMS still holds the task.
```

How often this happens is a number rather than a pile of incidents: the counter
`vanillabp.task.deliveries.unknown.workflow`, tagged with the adapter, the workflow module, the BPMN process and
the task definition. Nothing is written into the delivery store for it, because that record would sit in the
application which wrongly got the job while whoever investigates reads the records of the application which owns
the workflow.

A job of a workflow NOBODY owns ends the same way, and there the incident is the whole answer. That is what a
process instance left behind by an earlier run of your tests produces: its `canceling` listener job is offered to
the next worker of that job type, no database anywhere holds the aggregate, and the instance has to be removed
from the cluster.

So a shared job type is not a slow path, it is an outage of one task per delivery. Keep the applications apart by
their scope, which is what the two modes above are for.

Two lines of the same shape are about your own application rather than about somebody else's. Where two of your
workflow modules declare the same message name, signal name, error code, escalation code, job type or decision id,
both sides are named, because under `none` and under one adapter-wide `tenant-id` the cluster sees one name where
you mean two. A job type is the expensive one of those to get wrong here: a worker subscribes to it cluster-wide,
so the worker of one module fetches the jobs of the other. It is also the one name of that list the Camunda 7
adapter says nothing about, because a task definition is resolved inside its process there and nothing subscribes
to it engine-wide; a decision id reads the same on both, so a workflow module you move from one of them to the
other keeps the check. The same is said where a version the cluster STILL HOLDS carries such a name, which is where
a workflow module you deployed years ago can still reach into what you deploy today. Nothing of this asks the
cluster anything: those names are read off the files being deployed.

None of this can fail a boot and none of it has a property: it is one search per workflow module plus one per
decision table, and a cluster which cannot be searched is refused before any of it runs, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).

### Two adapter ids on one cluster

Migrating a workflow module from tenants to prefixes means running both scopes side by side for a while: two
adapter ids of type `camunda8`, one cluster, differing only in `name-clash-avoidance`, the new one first in
`vanillabp.prioritized-adapters`. New workflows start in the new scope, and the ones which are still running have to
keep being served by the old one. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#3-a-cluster-key-never-says-which-scope-it-belongs-to)

What tells the two apart is the scope a workflow was deployed under, the tenant respectively the prefixed process
id. It is not the key of a task: job keys, user-task keys and process-instance keys are unique per CLUSTER, so the
adapter of the new scope can address a task of the old one, and a credential which may use both tenants (a
migration has one) is not stopped by the cluster either. VanillaBP therefore compares the scope before an adapter
claims a workflow or a task, which is what keeps a message for an old workflow from being published under the new
name where nobody waits for it.

One consequence for such a setup: **it costs one search per election of a task**, and only where a second id
shares the cluster. An application with one Camunda 8 adapter pays nothing for it. That mapping of a task key to
its scope is a search like any other, and a cluster which serves none is refused while the adapter deploys anyway,
whether one adapter id addresses it or two, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).

Where each adapter id has a cluster of its own, none of this applies: keys cannot be confused across clusters.

## How many handlers run at once

Every worker of one adapter id shares a fixed number of execution slots, and a `@WorkflowTask` method holds one of
them for as long as it runs. That covers all four kinds of worker this adapter opens: one per task definition, one
per user-task lifecycle listener, one per start event the cluster fires itself, and one per process whose end is
reported. It covers every workflow module the adapter serves as well, so blocking inside a handler is never a
local decision.

The default is four slots on four platform threads. The Camunda client's own default is one, and one is too few
for a reason beyond throughput: nothing passed a number through, and on the 8.8 client that single thread also
scheduled the polls of every worker, so a handler which blocked stopped the adapter from asking the cluster for
work at all, and no client-side signal showed it. Measured against a real cluster, an unrelated job of another
worker waited 8 seconds behind a blocking handler with one thread, and 13 milliseconds with four.

The number counts handlers, not threads shared with anything else. Whichever mode you configure, the adapter hands
the client an executor of its own which schedules the polls on threads no handler can occupy. The 8.9 client keeps
the two apart by itself and the 8.8 client does not, and doing it in the adapter means an application behaves the
same on every line and can move between them without re-reading this page.

Size the number against your database connection pool rather than against the CPU. Every running handler holds a
connection for the length of VanillaBP's transaction, and the usual pools are ten (Hikari) or twenty (Agroal)
connections wide, so four leaves room for the rest of the application. Raise it where your handlers wait on remote
calls, and raise the pool with it.

```yaml
vanillabp:
  adapters:
    myengine:
      worker-threads: 8
```

At startup the adapter logs one line per adapter id naming the execution model, the number of slots,
`max-jobs-active` and the default `job-timeout`, because those four together are the sizing decision.

### A worker asks for work only while a slot is free

Your handlers holding every slot means your application has no capacity, and a job fetched then would sit in front
of the slots and spend the lock it was handed out with. So a worker of this adapter polls while a slot is free and
waits when none is. The job stays at the cluster meanwhile, where another instance of your application can take
it, and it is not late by more than the moment a slot needs to become free.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#18-the-adapter-supplies-the-executor-and-a-worker-asks-for-work-only-while-a-slot-is-free)

Asking is not the same as being answered, and that is the one gap. A worker's request sits at the gateway for
`request-timeout` and is answered the moment a job appears, so a request which was already parked when your last
slot filled still brings its batch. What the rule stops is the asking again, which is what turns one batch into a
queue.

Two more things it deliberately leaves alone. A worker whose handler just finished tops itself up right away,
which is the one case where fetching more is exactly right. And the rule decides how often work is fetched, never
how much one fetch brings - that is `max-jobs-active`, and what it does and does not bound is under
[timeouts and worker settings](#timeouts-and-worker-settings).

### A handler which never returns

A slot is free again when your method returns. A method which never returns, usually because a remote call it
makes has no time limit of its own, keeps its slot for as long as the application runs.

The worker itself stays healthy. It keeps asking for work while another slot is free, so other jobs of that job
type are served on. What is lost is the slot, and `worker-threads` is one lower from that moment on. Lose all of
them and the adapter stops asking for work on every worker of that adapter id, which is the rule above doing what
it says.

The case itself does not end. Its job keeps the lock it was handed out with, and the renewal which keeps a
long-running task locked runs only after your method returns, so here it never runs. When `job-timeout` passes,
the cluster hands the same job out again and your method runs a second time while the first run is still in it.
Where the activation carries a lease, which is the 8.10 line with `job-lease: use`, there is no race left: the
cluster takes the answer only from whoever holds the newest token, so the second run wins, and a late answer from
the first run is recognised as the superseded one and dropped with a line saying the work was done twice. The GA
lines have no token, so whichever run answers first is the one kept, and with a handler which never returns that
is the second run as well. What the first run hears when it finally answers is a job which is gone. Both are
under [a job somebody else holds](#a-job-somebody-else-holds).

The health check stays green through all of it, because the cluster is fine and so is the connection to it. What
says it is the log and the gauges.

`vanillabp.camunda8.execution.oldest.seconds` is how long the oldest handler of this adapter id has been running.
It rises and never comes down while a handler is stuck. `vanillabp.camunda8.execution.overdue` counts the handlers
which ran longer than the `job-timeout` of their own task, so each of them has lost the lock of the job it works
on. `vanillabp.camunda8.execution.slots.in.use` sits at the configured number meanwhile, while
`vanillabp.camunda8.jobs.waiting` stays at zero. That pair is slots nobody gives back, and it reads differently
from a busy application, where jobs wait in front of the slots.

**What to alert on.** Alert when `vanillabp.camunda8.execution.slots.in.use` equals
`vanillabp.camunda8.execution.slots.configured` and `vanillabp.camunda8.execution.overdue` is above zero at the
same time. That pair is the moment no worker of this adapter id asks the cluster for work any more. One overdue
handler beside a free slot is an application doing slow work and is not worth waking anybody for. Alerting on
`vanillabp.camunda8.execution.oldest.seconds` alone tells you the same thing later, because a handler which is
never coming back only ages.

The adapter watches the same pair itself and writes one WARN when it starts, naming every slot, what holds it, how
long it has been holding it, and the first twenty stack frames of the thread it runs on. Those frames are the
difference between knowing that something hangs and knowing what hangs, so the line usually names the call which
has no time limit. It is written once and not repeated while the state lasts, and one INFO says when a slot came
free again.

One more thing used to happen on the 8.10 line while it was built against an alpha, and it was not this
adapter's doing. Up to `8.10.0-alpha5` the Camunda client planned its next poll only when no job of that worker
was still in a handler, so from the first poll which brought nothing back that worker stopped asking at all,
even with free slots. It hit the one worker, which here is one job type. Camunda fixed it in `8.8.37` and
`8.9.18`, and carried the fix into `8.10.0-rc1` and into the release `8.10.0`. Every line is built against a
client which has it. It was reported to Camunda as SUPPORT-34723. Measured against `camunda/camunda:8.10.0-rc1` on 2026-09-25: with four slots and one
handler blocked, the worker kept asking and was handed the same job again as soon as its lock ran out, four times
over. So a handler which never returns does not only cost its own slot on this line, it is handed the same job
once per slot until it holds them all. And once it holds them all, the client can no longer complete a request of
your application either, because it answers its own requests on the executor those slots belong to. Where you still run an older 8.10 pre-release, `stream-enabled: true` keeps the jobs coming, because a
streamed job is not counted there.

The time limit belongs in your handler. Give the remote call it makes one of its own, where the call and the cost
of giving up on it are both known.

### Virtual threads

`worker-threads: virtual` runs each handler on a virtual thread instead of on a pool of platform threads. Nothing
else about the mode differs: the timing runs on threads of its own either way, and so does the rule above.

Virtual threads have no limit, and the client's limit counts per worker, so the mode is bounded by
`worker-threads-bound`. Its default is the same four the platform mode would have used, which means switching the
mode changes how threads are made and not how much runs at once.

Whether a handler pins its carrier thread was measured before this mode was offered, on Java 21 with
`-Djdk.tracePinnedThreads=full` and the `jdk.VirtualThreadPinned` JFR event: Spring's transaction manager and
Narayana on Quarkus, each against H2 and against PostgreSQL, produced no pinning at all. An older driver may still
hold a monitor across a blocking call, and JDK 24 removes the question for everyone. If your stack is exotic, take
the measurement yourself before switching.

## Timeouts and worker settings

All of these keys live at `vanillabp.adapters.<id>.*`. The scope column says where else a value may be set, where
the most specific one wins (see
[task-scoped adapter configuration](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#task-scoped-adapter-configuration)).

| Property | Scope | Default | What it decides |
|---|---|---|---|
| `worker-threads` | adapter | `4` | how many handlers of this adapter id run at once, as a number of platform threads or the literal `virtual`. Size it against the connection pool, see [above](#how-many-handlers-run-at-once) |
| `worker-threads-bound` | adapter | `4` | how many handlers run at once while `worker-threads` is `virtual`. It defaults to the number the platform mode would have used, so the mode is a decision about threads and not about load. Configuring it without `virtual` fails the boot, because it would be ignored |
| `max-jobs-active` | adapter | eight per slot, at most `32` | how many jobs ONE worker holds while its handlers work them off. It bounds that worker's queue and nothing beyond it: the client activates at most this many minus what it has not finished, and asks for more once that is down to thirty percent of it. The workers of one adapter id share the execution slots, so this number times the number of your workers is what could stand in front of them - which is why they only ask while a slot is free, see [above](#a-worker-asks-for-work-only-while-a-slot-is-free). At four slots the default is the client's familiar 32; at one slot it scales down to 8, so the last job of a batch waits for seven handler runtimes instead of thirty-one. Camunda's rule is `max-jobs-active < slots × (job-timeout / average handler runtime)`. A value below the slot count fails the boot: some slots could never be busy |
| `job-timeout` | adapter, module, workflow, task | `PT5M` | how long a delivered job stays locked for the worker. Longer than the worst-case runtime of the handler PLUS the queue in front of it, which is what `max-jobs-active` sizes |
| `async-task-lock-renewal` | adapter | `PT1H` | how long the lock of a job left open by a `@TaskId` handler is extended for, and with it how often that lock is renewed. It has to sit clearly below `vanillabp.delivery.retention` (seven days, and following `vanillabp.outbox.retention` where you do not set it), because the record of the delivery is what answers the redelivery which renews the lock, and a value which is not below it fails the boot. What an hour costs is one activation, one read of the delivery record and one lock command per open task per window, which is 0,28 per second at 1.000 open tasks and 2,8 per second at 10.000, on the same execution slots your handlers run on |
| `async-task-max-age-action` | adapter | `report` | what this adapter does with a task VanillaBP reports as older than `vanillabp.delivery.max-task-age` allows. `report` leaves it at that message, `incident` stops renewing the lock and fails the job, so the cluster raises an incident naming the workflow aggregate and the age. See [a task nobody completes](#a-task-nobody-completes) |
| `retry-backoff` | adapter, module, workflow, task | `PT10S` | how long the cluster waits before it hands a FAILED job out again. Without it the redelivery is immediate, so a handler failing on something which needs a moment (a locked row, a service which is restarting) burns its three retries before the cause has passed, and the incident says nothing about what really happened. Ten seconds leaves a transient cause time to clear and still lets three retries be done within half a minute. Size it against how long the dependency your handlers call needs to come back, not against the length of the handler. A job failed with no retries left carries no backoff, because there is no next attempt to delay. Your MODEL may name it as well, see [a backoff the model brings](#a-backoff-the-model-brings). See [when the cluster says it is busy](#when-the-cluster-says-it-is-busy) |
| `shutdown-grace` | adapter | `PT20S` | how long a shutdown waits before the client is closed: for the handlers this adapter still has inside the application, and for its workers to be released by the cluster, which can take up to `request-timeout` and is what keeps the next start from waiting for a lock (see [after a restart](#what-a-restart-costs-the-application-which-starts-next)). Every shutdown pays part of that request window, even one with nothing in flight, so this key is the ceiling on the wait and `request-timeout` is its length. Longer than an ordinary handler and below the shutdown budget of whatever runs the application, so VanillaBP is never the reason a container is killed: Spring Boot's `spring.lifecycle.timeout-per-shutdown-phase` and Kubernetes' `terminationGracePeriodSeconds` both default to 30 seconds, and raising the grace above them means raising those too. `PT0S` switches the waiting off. See [a restart while work is in flight](#a-restart-while-work-is-in-flight) |
| `health-timeout` | adapter | `PT2S` | how long the health endpoint waits for the cluster to answer its topology request. The check runs on the thread serving the health request, and whatever polls that endpoint has a timeout of its own: Kubernetes' readiness probe defaults to one second and gives up after three failures, so a check waiting longer than the probe turns a slow cluster into a failing probe without ever reporting DOWN. Two seconds is far above the round trip to a healthy cluster and below what a probe is willing to wait. The client's own `request-timeout` is deliberately not reused: ten seconds is right for a command carrying work and wrong for a question about liveness. `PT0S` switches the check off, and the adapter then reports UNKNOWN saying so. See [what an operator gets to see](#what-an-operator-gets-to-see) |
| `startup-wait` | adapter | `PT10M` | how long the start waits for a cluster which is not answering yet. Asked with a topology request, the same question the health check asks, before the first round the adapter makes to the cluster: the tenant check, the deployment, the question whether the cluster can be searched and the version queries all fail together while a cluster is still booting, and waiting once covers all four. Three things end the wait, whichever comes first: the cluster answers, the wait runs out and the start ends naming the address, the time waited and the last answer, or the cluster answers something a repetition cannot change (a rejected request, a refused tenant) and the start ends at once. Ten minutes is long because the case it is for is a cluster booting together with the application; it costs a late abort and not a late diagnosis, because a line every few seconds carries the cluster's last answer from the first attempt on. `PT0S` switches the waiting off, and the start then fails on the first round it cannot make. See [a cluster which is not there yet](#a-cluster-which-is-not-there-yet) |
| `vanillabp.delivery.max-task-age` | global, workflow module, workflow, task | `P30D` | how long a task may wait for its asynchronous completion before VanillaBP reports it. Not a Camunda 8 key and written here in full for that reason: the age is the same question on every BPMS, see [an open task and how old it is](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#an-open-task-and-how-old-it-is) |
| `poll-interval` | adapter | `PT0.1S` | how long a worker waits before asking for work again. This is the client's own default and there is no reason to change it before you have measured one |
| `request-timeout` | adapter | `PT10S` | how long a request to the cluster may take, which for an activation request is the long-polling window. Shortening it makes things worse: measured against 8.8, a shorter window cost 5.5 times the activation requests for a worse tail, so this property exists for the case nobody has met yet. It is the deadline of every OTHER request as well, the deployment of a workflow module and every search included, so a value below a second lets a healthy cluster answer too late and the boot says so; a value which is not positive ends the boot, because a request without time cannot do anything |
| `stream-enabled` | adapter | `false` | whether the cluster PUSHES jobs to the workers instead of only answering their polls. It lowers the delivery latency and adds no concurrency, and it makes the client wrap the execution slots in a second limit of `max-jobs-active` permits whose acquire waits for the job timeout, so with streaming on the effective limit is the smaller of the two |
| `stream-timeout` | adapter | the client's | how long a job stream stays open before the client re-opens it. Only relevant with `stream-enabled` |
| `message-time-to-live` | adapter, module, workflow, message | the client's `PT1H` | how long the cluster keeps a published message. The number does two jobs which pull apart: it BUFFERS a message published before its subscription exists, which wants it large, and it is the window a message id DEDUPLICATES in, which wants it small — which is why it resolves down to the single message, so a catch event whose message may repeat every minute and one published long before its subscription can differ. The most specific level is `workflows.<w>.messages.<messageName>`, a map of its own next to `tasks`: a message is not a task. `<w>` is the process whose model waits for the message, also where that is a called process and you correlate through the process service of its caller. Unset means unset — the client's own default applies and VanillaBP sets nothing on the command. Shortening it does NOT buy a short deduplication window, because the cluster sweeps expired ids on its own interval, see [message deduplication](Deviations#message-deduplication-lasts-as-long-as-the-message-ttl). A workflow started BY message reads the adapter level only: there the deduplication is wanted for as long as possible |
| `max-message-size` | adapter | the client's | the largest message the client accepts, in bytes |
| `keep-alive` | adapter | the client's | the keep-alive interval of the client's connections |
| `max-http-connections` | adapter | the client's `100` | how many HTTP connections the REST transport may open. Every worker holds one of them while it waits for work, and this adapter opens one worker per process and kind, so an application with as many workers as the pool has connections leaves none for the requests which answer a job. What waits then arrives up to one `request-timeout` later, and nothing else in the log explains it. The start says so and names both numbers and this key. It raises nothing on its own: the size of the pool is your decision about your own resources. Measured on 2026-09-26 against `camunda/camunda:8.10.0-rc1`, 115 workers against the client's 100 connections took 10412 ms where the same 115 against 256 took 215 ms |
| `override-authority` | adapter | none | the authority a TLS certificate is verified against, for a gateway reached under another name than its certificate carries |
| `workflow-visibility-timeout` | adapter | `PT10S` | how long VanillaBP keeps looking for a workflow this cluster holds but does not report yet, see [below](#the-lag-of-the-query-api) |
| `ended-workflow-visibility-timeout` | adapter | `PT3S` | the same window for a workflow the ENGINE no longer holds, where all that is still on its way into the query API is the end of that workflow. The adapter asks the engine before it searches, so it knows which of the two cases it is in, see [below](#the-lag-of-the-query-api) |
| `job-lease` | adapter | none, and it has to be set | whether the jobs this adapter holds from the activation to the answer are activated with a lease. On a release line whose cluster has one, a missing value ends the boot: a lease cannot be taken back per job, so it is not something to default into. On 8.8 and 8.9 the key is accepted and ignored with one line in the log, so one configuration serves an application on either line. See [a job somebody else holds](#a-job-somebody-else-holds) |
| `allow-connectors` | adapter, module, workflow | `false` | whether an element built from an element template (`zeebe:modelerTemplate`) is left to the runtime which owns it, a Camunda connector in almost every case. With it on, such an element gets no wiring validation and no worker, see [the BPMN model](#the-bpmn-model-for-camunda-8). It resolves at three levels rather than four: the task level is keyed by the task DEFINITION, and a connector's task definition is the connector's own type, which every element using that connector shares, so it could not address one element. The model decides that instead. VanillaBP 1 had this key at the root of `vanillabp.*`, where a more specific level could only turn it ON; here the most specific configured value wins in both directions, so a workflow module may switch OFF what the adapter switched on. Every boot of a module which allows connectors writes a warning naming the elements and what they cost, and no key silences it |
| `allow-listeners` | adapter, module, workflow | `false` | whether a listener you modelled - a `zeebe:taskListener` of a `zeebe:userTask` or a `zeebe:executionListener` of any element - is served by a `@WorkflowTask` method. Off means a model carrying one does not boot, and the message says what to do; on means one method per listener, the job type of the listener being the task definition. It resolves at three levels rather than four for a reason of its own: the task level is keyed by the task DEFINITION, and whether a listener becomes a task at all is what this key decides, so there is no task definition to key a level by yet. VanillaBP 1 served the task listener of a user task and said nothing about it. Every boot of a module whose listeners are served writes a warning naming them and what they cost, and no key silences it, see [the BPMN model](#the-bpmn-model-for-camunda-8) |

Choose `job-timeout` **longer than the handler's worst-case runtime**. A too-short timeout hands the job to a
second worker while the first one is still working, and two deliveries running at the same time both reach the
handler - what VanillaBP remembers about a delivery can only speak about work which is already committed (see
[a repeated delivery](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again)).
The queue in front of the handler counts too: with `max-jobs-active` at 32 and four slots, the last job of a full
batch waits for seven handler runtimes before its own starts, while its lock has been running down all along.

```yaml
vanillabp:
  adapters:
    myengine:
      type: camunda8
      job-timeout: PT5M                 # adapter level (base)
      retry-backoff: PT10S              # adapter level (base)
      async-task-lock-renewal: PT1H     # adapter level only
      async-task-max-age-action: report # adapter level only
  workflow-modules:
    loan-approval:
      adapters:
        myengine:
          job-timeout: PT2M       # per workflow module
      workflows:
        LoanApproval:
          adapters:
            myengine:
              job-timeout: PT1M   # per workflow (BPMN process ID)
          tasks:
            assessRisk:
              adapters:
                myengine:
                  job-timeout: PT10S     # per task (task definition)
                  retry-backoff: PT30S   # per task, for a slow dependency
```

**A job type has exactly one timeout.** Workers subscribe by job type, so if the SAME task definition appears with
DIFFERENT resolved job timeouts within one module, the startup fails with a guiding message. Give the definitions
distinct names or align the timeouts.

### A backoff the model brings

There is a second place `retry-backoff` can be written, and it is the BPMN model: a task header named
`retryBackoff` on the element, carrying an ISO-8601 duration. VanillaBP 1 read it, VanillaBP 2 reads it
again, and a model which has one needs no change.

```xml
<bpmn:serviceTask id="assessRisk">
  <bpmn:extensionElements>
    <zeebe:taskDefinition type="assessRisk" />
    <zeebe:taskHeaders>
      <zeebe:header key="retryBackoff" value="PT30S" />
    </zeebe:taskHeaders>
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

The header is read from the JOB, not from the model while deploying. A Camunda 8 job carries the headers of
the element it comes from, so the adapter scans nothing, and the value holds for process versions this
application never deployed - which is exactly the situation of an application arriving from version 1.

**Which of the two wins.** The more specific statement does, and the header is a statement about one single
task: it beats `retry-backoff` at the workflow, the workflow-module and the adapter level. Against the task
level of `retry-backoff` it loses, because between two statements of the same reach the one you can change
without deploying wins. Where both are set and differ, one INFO line per element says which value the cluster
gets and where it came from.

That is also the choice between the two ways. The header travels with the model and stands where the modeller
sees the task; changing it means deploying the model, and on Camunda 8 a changed model is a **new process
version**, which running instances do not move to. The property costs a restart and no new version. So: to
turn the value in operation, configure it; to keep it with the process, model it.

A header which is not an ISO-8601 duration is a typo, and it is treated as one. The adapter warns once per
element - naming the workflow module, the BPMN process, the element and the value - and the configured value
applies. Version 1 answered the same typo with a backoff of zero, which reads like "no backoff wanted" and
hands the failed job out again at once. The warning comes when a job of that element fails and not while the
application boots, because a model deployed long ago cannot be corrected by the boot which would complain
about it.

### What a worker fetches

A Camunda 8 worker which names no variables receives the complete variable scope of the process instance with
every single job. Camunda advises against that in plain words, and warns that the scope can be tens of variables
of arbitrary size. VanillaBP is in a better position than a plain client user: your workflow aggregate is the
source of truth, your `@WorkflowTask` method is handed that aggregate out of your own database, and the job
therefore has to carry only what the ADAPTER reads out of it. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#8-a-worker-fetches-only-the-variables-somebody-actually-reads)

That is a short list, and the adapter derives it per worker from the models you deployed:

- the variable holding the workflow aggregate's id, named after your aggregate's id attribute. Every worker begins
  by reading it, which is how the delivery finds your aggregate;
- the multi-instance variables of the iterations around the element the job belongs to, which the adapter injected
  into your model while deploying it. They are what `@MultiInstanceIndex`, `@MultiInstanceTotal` and
  `@MultiInstanceElement` are answered from. Where the element sits in a process another one calls, the iterations
  of the CALL ACTIVITY count too, so the list covers every place that process is called from. Where a call
  activity names the process it calls by an expression, no deployment can say which process that is, so every
  worker also asks for `vanillabpMiParents`, in which such a caller hands its iterations down (see
  [a name written as an expression](#a-name-written-as-an-expression)). A worker of a process
  nobody calls that way pays nothing for it: the variable is not there, and a name which is not there does not
  reach the job at all;
- every variable a `@TaskParam` of the methods serving that element asks for. VanillaBP reads those names off your
  annotations while it wires your application, so the list follows your code: adding a parameter to a method is all
  it takes for its variable to travel with the job, whether or not your BPMN model mentions the name anywhere. The
  workflow-end listener is the exception, since a `@WorkflowEnded` method cannot declare a `@TaskParam`.

What is left out is everything nobody reads - what only the aggregate sync wrote into the instance, and what your
model declares for its own purposes. If your aggregate has a few large attributes, that is the whole of what
Camunda's warning is about, and it is a copy of data your method is holding anyway.

The list belongs to the worker rather than to one job. One worker serves a job type across all BPMN processes of a
workflow module, so its list is the union over everything it serves, and two processes whose aggregates have
differently named id attributes both work: `fetchVariables` is a list. The adapter sorts it, because the gateway
treats two job streams as equivalent only when job type, worker name, timeout and fetch variables match, and that
has to stay true after a restart of the same application version.

Two workers ask for everything. The worker of a start event the cluster fires itself hands the variables of that
start to VanillaBP, which copies them into the aggregate it builds for you, so there is nothing to leave out. And
where no workflow service serves the BPMN process at all, the id variable cannot be named, and asking for
everything is better than asking for a list which may be missing the one name the handler needs.

A method wired by the BPMN element rather than by the job type is part of that list too. `@WorkflowTask(id =
"FE_byId")` names the element and never the job type, so the adapter asks for the parameters of both names. Asking
for the job type alone left such a method without the variable it declares, and the delivery then failed with the
message below rather than handing it a null.

No key asks for more. A `@TaskParam` does not need one: the name it spells out is part of the derived list. What
is left is a variable reaching a handler under a name no annotation carries, assembled while the delivery runs. Such
a read is not silently answered with a null. It fails the delivery with a message naming the variable and the list,
so you get an incident instead of a handler computing on nothing. Read such a value from the workflow aggregate
your method already receives. Everything VanillaBP knows about a workflow lives there, and a value read from the
aggregate works on every BPMS rather than only on this one.

Snapshots of version 2.0 had a key `fetch-variables: all` which made a worker fetch every variable. It is gone. If
your configuration still sets it, at any level, the start ends with a message naming every key which sets it.
Remove them. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#8-a-worker-fetches-only-the-variables-somebody-actually-reads)

Each worker writes one line at DEBUG when it opens, naming what it fetches. When a variable a handler used to see
is suddenly gone, that line is where to look first.

### The lock of the workers which serve no task

Three of the four worker kinds do not belong to a task: the user-task lifecycle listeners, the start events the
cluster fires itself, and the processes whose end is reported. They run your code inside a transaction exactly
like a task does, so their lock is `job-timeout` as well, resolved at adapter, workflow-module and workflow level.
There is no task level for them, since there is no task to name. The default is the same five minutes, not a
shorter value: there is no reason for two rules.

What an expiring lock means differs per worker, and in all three cases the cluster hands the job out again rather
than failing it:

- a **user-task listener** job gates the transition of a user task. Until it is completed the task is not created
  respectively not cancelled, and after the lock expires your `@TaskEvent` handler is called a second time for the
  same task.
- a **start-event listener** job gates everything behind the start event. Your `@WorkflowStartedByBpms` method
  builds the workflow aggregate when the job is delivered, and the id it gave that aggregate is written into the
  instance once the job is completed. A job whose lock expired before that calls your method a second time, and
  the id your method chooses decides what happens then: the same id finds the aggregate which is already there
  and nothing is saved twice, a fresh id builds a second workflow aggregate. Derive the id from a value the start
  brings with it where a second one would be wrong.
- a **workflow-end listener** job is what lets the finished instance disappear. After the lock expires the
  `@WorkflowEnded` method is called again for the same workflow.

### The lag of the query API

`workflow-visibility-timeout` covers the lag of the query API. Finding a workflow means searching that API, and an
exporter feeds it asynchronously, so a workflow started moments ago is not searchable yet. Where VanillaBP knows
this cluster holds the workflow (it dispatched the start itself, or this cluster delivered a job of that workflow),
it keeps asking for this long instead of reporting the workflow as unknown. That is what makes "start a workflow,
then correlate the message which lets it continue" work in one go. Raise it for a slow exporter; a workflow nobody
started still fails immediately, so raising it costs nothing but patience in the case it was raised for.

`ended-workflow-visibility-timeout` covers the other half of the same lag, and it is much shorter. Before the
adapter searches, it asks the ENGINE whether it still holds the workflow, which the engine answers from the
partition in a millisecond or two. A workflow it no longer holds ended, and it has been in the query API for as
long as it ran, so the only thing still on its way there is the END of it: measured in September 2026 that took
176 to 445 ms on 8.10.0-alpha5, 255 ms on 8.9.19 and 2068 ms on 8.8.37. Three seconds covers the slowest of them,
and it is one number for every line because a cluster may be newer than the line you build against. It is not
zero, because a workflow which starts and ends within milliseconds is gone from the engine before the query API
has heard of it at all, and reporting such a workflow as unknown would send the next operation of a migration to
the other BPMS.

The same window applies where a push of a changed aggregate has to find the scope a task runs in: that scope, too,
is read from the query API. If it stays unknown, the adapter warns and skips the push instead of writing at the
workflow's own scope, which every branch of the workflow reads - a value meant for one iteration of a
multi-instance subprocess would silently overwrite what the siblings see.

### An asynchronous task, and the identity of a delivery

A task left open by a `@TaskId` handler keeps its job, and the adapter extends that job's lock by
`async-task-lock-renewal`. When the window passes the cluster hands the very same job out again, VanillaBP answers
that delivery with the outcome it recorded when the handler ran, and the adapter extends the lock by another window.
The renewal is therefore driven by the cluster's own redelivery rather than by a timer of VanillaBP's, your handler
never sees any of it, and the job survives for as long as the workflow needs it. What a redelivery does not do is
invoke the handler again: the cluster identifies a job by its KEY, which stays the same across every redelivery.

The window is one hour by default, and the number is a relation rather than a preference. The record answering the
redelivery is kept for `vanillabp.delivery.retention`, seven days by default, so the window has to stay well below it;
an hour is a factor of 168, which survives a retention somebody lowered without thinking about this. Going lower
costs more than it looks: every renewal is an activation, a read of the delivery record and a lock command, and it
runs on the same execution slots your handlers use. A window which is not below the retention ends the boot with a
message naming both properties and both values.

The key used to be called `async-task-timeout` and it meant something else, a horizon of fourteen days a job's lock
was extended to once. That horizon outlived the records which keep a redelivery from running the handler again, so
every asynchronous task open longer than it was processed twice without anybody being told. Configuring the old key
now ends the boot with a message naming the new one.

### A task nobody completes

Nothing in the renewal asks whether the task is still expected, and there is deliberately no callback for it: an
application which knows its task is obsolete has `ProcessService#cancelTask`, and one which lost track of the task
could not answer such a question truthfully anyway. What VanillaBP does instead is measure. The delivery record
carries the moment the handler ran, so the distance to now is the age of the open task, and
`vanillabp.delivery.max-task-age` says how long that may be. It is thirty days by default and it reports rather than
acts, because a task waiting for a person or for a partner may legitimately run for weeks. The report is one WARNING
per task naming the workflow module, the process, the workflow aggregate and the age, not one per renewal.

On Camunda 8 there is somewhere better to put it than a log, which is what `async-task-max-age-action: incident` is
for. The adapter then stops renewing the lock of an overdue task and fails its job with no retries left, so the
cluster raises an incident carrying the same facts. Operate shows it next to every other incident, and resolving it
means completing or cancelling the task and retrying the job there. Camunda 7 and the Process-Engine-API have no lock
to renew and therefore nothing to add beyond the report.

**A job key is unique inside ONE cluster, and that has one consequence worth knowing.** VanillaBP remembers a
processed delivery under the adapter id together with the job key the cluster gave it, so two adapter ids never share
an identity - a migration between two clusters, which is exactly two differently configured `camunda8` adapter ids,
is safe even though both clusters hand out the same job keys. What is NOT safe is keeping one adapter id while
REPLACING its cluster: a rebuilt cluster (a restore, a freshly created environment) starts its keys over, so a record
of the old cluster can answer a delivery of the new one and that task is silently skipped.

When you replace a cluster, delete the records of that adapter id. Both stores keep it in a field of its own, which
is what the statement matches:

```sql
DELETE FROM VANILLABP_TASK_DELIVERY WHERE ADAPTER_ID = 'my-c8'
```

```js
db['vanillabp-task-deliveries'].deleteMany({ adapterId: 'my-c8' })
```

Do not match the key instead. It reads `<adapter id>|<workflow module>|<process>|<event>|<delivery id>` only while it
stays within 512 characters; a longer one is stored as `sha256:` followed by the digest of the whole key, so a row
beginning with `sha256:` is a key which did not fit rather than a damaged record. A `LIKE 'my-c8|%'` therefore misses
exactly the records belonging to the longest identifiers, which is not a random sample of the table.

One case the column does not cover: a record written before `ADAPTER_ID` existed has none, and those rows answer to
`ADAPTER_ID IS NULL` respectively `{ adapterId: null }`. Nothing can attribute them any more, so where this adapter
is the only one writing to the table, empty it and be done; where several write to it, the key prefix is all there is
for those rows, with the miss above. The records are hints about work which is already committed, so losing them
costs nothing but the deduplication window.

A job whose handler failed - and a failed commit counts, for instance because another branch of the workflow
changed the workflow aggregate in between
([two writers on one aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#two-writers-on-one-aggregate)) -
is reported to the cluster as failed. The cluster then counts the job's remaining retries down and redelivers it,
and raises an incident once they are used up; Operate shows it, and resolving it means fixing the cause and
retrying the job there. VanillaBP owns the transaction of a job it delivers, so the guiding message naming the
conflict is logged by the application before the job is reported as failed.

### Asking about open user tasks

Whenever the cluster hands your application a job, VanillaBP looks at the other tasks it believes are open in
that workflow and reports the ones which are gone as `CANCELED`, see
[`@TaskEvent CANCELED` arrives at the next wake-up](Deviations#taskevent-canceled-arrives-at-the-next-wake-up-of-the-workflow).
The user tasks among them are left out of that question by default, and `probe-open-user-tasks` adds them:

```yaml
vanillabp:
  adapters:
    c8:
      probe-open-user-tasks: true    # default: false
```

You want it where a user task of yours can disappear past VanillaBP: a task list completing it, an operator, a
second application on the same cluster. You do not want it for the everyday case, because VanillaBP writes a
`canceling` listener next to every user task it manages and the cluster reports `CANCELED` straight from there.

**A cancellation answered with `404` has not necessarily ended the instance.** The first cancellation of a process
instance answers `204` and every further one `404`, which reads like "this instance is gone". It is not, as long
as the instance carries a user task VanillaBP manages: such an instance terminates only once the `canceling`
listener job of that task is answered, and nobody answers that job while no application of yours is running.
Measured on 2026-09-25 against `8.10.0-alpha5` and `8.9.21`: with the job left unanswered the instance was still
alive 130 seconds later, and it ended 0.52 seconds after a worker took the job. So a script which cancels
instances and reads the `404` as "done" cleans up too early, and the instances it thinks are gone can still hand a
job to the next application which asks. Wait until the instance leaves the search instead, and keep an application
running which answers the listener job.

**A `404` tells you about the key you handed in, not about the task.** This is a user-task command, so it asks
about a user-task key. Give it a job key and it answers `404` while the task is wide open. A user task a job
worker serves has such a key: a plain BPMN user task, the shape VanillaBP 1 modelled up to its release 1.6.3,
for which the cluster keeps no user-task record at all. Measured on 2026-09-28 against `camunda/camunda:8.8.39`,
`camunda/camunda:8.9.21` and `camunda/camunda:8.10.0-rc1`, on the job key of such a task: the empty
`UpdateUserTask`, `UserTaskGet` and the user-task search all answered "not found" for a full minute, while the
job command on the same key was accepted and the engine said it still holds the instance. So the kind of key is
the condition for reading a `404` as "the task is over". You have to know it before you ask; the answer does not
tell you. It works the other way round too: hand a user-task key to a job command and you get `NOT_FOUND` for as
long as the task is open. VanillaBP is caught by neither, because it reads the kind of task off the model and
sends only the command which fits. Your own task list, or a script which rebuilds this question, can be.

What the question costs is one round trip per open user task of a workflow which is still running, and one side
effect. The command is an update which changes nothing, and the cluster fires a modelled `updating` task listener
on it anyway. Where your application serves that listener, VanillaBP recognises the job it caused and closes it
without calling your method, so you pay one job and nothing else.
Where the listener belongs to somebody else - a connector, a worker you do not run - VanillaBP sends no probe for
that element at all: to such a worker the probe is a real update, and a job nobody answers leaves the task in
state `UPDATING` for fifteen seconds while assigning and completing it are refused.
A model gets there in one way only, because a listener no method of yours serves ends the boot of a process one of
your `@WorkflowService` classes claims, and a process none of them claims gets no task delivered at all: the element
carries a `zeebe:modelerTemplate`, which is how your model says that another runtime answers the job.

One thing to know if you run with very few execution slots. The update does not return until the listener job it
fired has been answered, and where your application serves that listener the answer comes from one of your own
[slots](#how-many-handlers-run-at-once). The probe holds the slot it runs on while a second slot serves the job,
so an application with `worker-threads: 1` and a served `updating` listener waits out the cluster's fifteen
seconds and learns nothing. No task is harmed by that, the wake-up is just slow.

One sender, and it is not your application. VanillaBP sends these updates. Your code does not talk to the cluster
at all, and that is the point of the library: an application which reaches for the Camunda client no longer runs
on another BPMS, and a move which is a Maven profile here turns back into a rebuild. A task list of your own reads
and completes through the `ProcessService` for the same reason. The numbers below say what going past that costs.
They are not an invitation.

A probe holds the task while it runs. The task stands in state `UPDATING` from the update until its listener job
is through, and the cluster refuses EVERY command against a task in that state with HTTP 409 `INVALID_STATE`.
Assigning it and completing it are refused just as another update is, whoever sends them.

How long that lasts was measured on 2026-09-22 against a cluster of version 8.9.19, over twenty probes of a task
whose `updating` listener this application serves: 60 to 145 milliseconds per probe. The window opens again with
every probe, and the probes lie closest together in the first second of a workflow, because the check runs after
every listener job and after every job your application is handed. An element whose `updating` listener nobody
answers is the worse case, fifteen seconds, and it is why VanillaBP never probes one.

A 409 about a user task which exists is not a failure. It says the cluster is busy with that task, and the answer
is to send the command again. Every sender in the adapter reads it that way: this check counts the task as still
there, and `completeUserTask` lets your transaction commit and repeats afterwards until the task is free. Code
which sends its own commands gets the refusal raw and has to repeat on its own.

The workflow itself is asked about first, once, whatever this key says. That question is a command the engine
refuses, it costs one to two milliseconds, and where the engine no longer holds the instance it answers for every
task of that workflow at once.

### A job somebody else holds

`job-lease` decides whether the jobs this adapter holds from the activation to the answer are activated with a
lease. From the 8.10 line on a leased job carries a token, and the cluster takes the completion, the failure and
the BPMN error of that job only from whoever holds the current one. Every new activation of the job hands out a
fresh token and makes the one before it stale.

The case it is for is a lock which expires while your handler is still running. The cluster hands the job out
again, your method runs a second time, and both runs try to answer. Without a lease the first answer wins, and
which run that is comes down to which one finishes first. The age of the activation decides nothing. The run which
loses gets its command rejected with `NOT_FOUND` and logs a warning, and that warning reads exactly like a job
which is long gone. Measured against `camunda/camunda:8.9.19` on 2026-09-21 with one pod and one worker: both
orders were run, and both times the run which answered first was the one the cluster kept. With a lease the answer
of the older activation is refused whenever it arrives, and the workflow continues with what the newer run wrote.
The work is done twice either way, which is what `job-timeout` is there to prevent; a lease only makes the outcome
the better of the two.

```yaml
vanillabp:
  adapters:
    myengine:
      type: camunda8
      job-lease: use          # or: do-not-use
```

There is no default, and on a line which can lease the boot stops until you write one of the two values. The
reason is that a lease cannot be taken back. No command removes one, and a worker of the same job type which does
not lease never sees a leased job again. So an application which leased jobs and then moves BACK to the 8.9 line
leaves those jobs standing: its new workers do not lease, and the cluster keeps the leased jobs for a leasing
worker which no longer exists. The same holds for two applications side by side under the name-clash avoidance
modes `use-prefix` and `none`, where two adapter ids can share a job type: an application still on 8.9 starves on
exactly the jobs the 8.10 one leased. Under the default mode the job type carries the adapter id, so there the
case does not arise.

Not every worker leases. The ones which do are those holding their job from the activation to the answer: the
user-task listeners, the listeners you modelled, the cancel listeners VanillaBP writes, the start events the
cluster fires itself and the end of a workflow. A task worker leases only where none of the tasks it serves can
stay open, because a task completed later through `ProcessService#completeTask` is completed by a dispatcher which
holds no token. One asynchronous task definition among the ones a job type serves is enough to switch the lease
off for that worker.

On 8.8 and 8.9 the key is read, ignored and reported in one line of the boot log. Nothing there has a lease, so
an application which moves between lines keeps one configuration.

One more thing to check before you switch it on: an extension which opens workers of its own on the same cluster
has to lease with the adapter. Two components serving one job type with different opinions is the starvation the
ratchet describes, and the extension's workers are the ones which would starve. Leave the key at `do-not-use`
while an extension of yours has not followed.

A lease also costs something when the cluster loses an activation. Now and then the cluster activates a job for
a request which has just ended, usually because a long poll timed out in the same moment the job became free.
Without a lease the gateway gives such a job back at once. With a lease it cannot: its FAIL command carries no
token, and the cluster refuses it. The job then waits until the lock of the lost activation runs out, which is
the `job-timeout` of that worker. Nothing is lost, but the delivery is late by one `job-timeout`. Measured against
`camunda/camunda:8.10.0` on 2026-10-06, a test of this adapter met it in 1 of 23 runs. This is a defect of the
cluster, not of VanillaBP.

### A restart while work is in flight

Deploying a new version means stopping an application which is working. Camunda 8 leaves what happens to that work
to the client, and the client does very little: closing a worker returns without waiting for the jobs it already
handed to a handler, and closing the client interrupts every running handler a few milliseconds later. An
interrupted handler throws, and an adapter which answers every failure by failing the job would spend one of that
job's three retries on each restart. A rolling restart across replicas could walk a job into an incident which has
nothing to do with your business logic. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#6-a-restart-waits-for-the-cluster-to-let-go-of-the-workers)

So the adapter drains before it closes. When a workflow module stops, its workers are closed first, which ends the
delivery of new jobs, and then the shutdown waits `shutdown-grace` for the handlers which are still inside your
code. A handler which returns in that window commits and completes its job as if nothing had happened, and the
usual case is that a shutdown pays a few hundred milliseconds and nothing is left behind. A module with nothing in
flight is not waited for at all.

What is still running when the grace period passes is named in the log, one line per job, carrying the job key and
the task. Those handlers are then interrupted by the closing client, and this is where the second half of the rule
applies: **while the module is shutting down, a failing delivery is not reported to the cluster as a job failure.**
The rule is the adapter's state and never the kind of exception, because a handler interrupted by the shutdown
throws like any other one. Such a job simply keeps its lock. The cluster hands it out again once the lock expires,
with its retries untouched, and VanillaBP answers that redelivery from its delivery record: work which was already
committed is not repeated, and work which was not reaches your handler once more. Each of those jobs is logged at
INFO with its key, because a job left behind by a restart is a normal event and should still be a visible one.

All four kinds of worker follow it. A service task, a user-task lifecycle listener, a start event the cluster fires
itself and the end of a workflow are treated the same way, which matters most for the listener: it fails with no
retries left, so before this rule a restart during a notification produced an incident for something nobody did
wrong.

What the grace cannot do is protect a handler from a process which is killed rather than asked to stop. After a
`SIGKILL` or a `terminationGracePeriodSeconds` which ran out, the jobs in flight stay locked and come back when
their lock expires. That is the same outcome as a cut-off handler, only without the waiting. Size the grace so it
fits under the runtime's own budget and the case stays rare.

### What a restart costs the application which starts next

A worker asks the cluster for work with a long poll, and that request waits at the cluster until work turns up or
`request-timeout` (ten seconds) passes. Closing the worker does not cancel it, and neither does closing the client:
the request stays where it is. A job created while it is still there is handed to it, counts as activated, and
nobody answers it, so the worker of the application which is running by then sees that job only once `job-timeout`
expired. Measured against `camunda/camunda:8.9.16` with the plain Camunda client, one application closed and the
next one starting seven seconds later, the first job took the full lock in all twenty runs (20027 to 21559 ms at a
lock of `PT20S`); with twelve seconds between them, which is beyond the request window, it took twenty
milliseconds.

This is the REST transport, which is what `prefer-rest-over-grpc` defaults to. Over gRPC the same scenario delivers
in milliseconds, because closing the client cancels the request: the cluster's gauge
`zeebe_long_polling_queued_current{protocol="grpc"}` drops to zero the moment the client goes down, while the same
gauge with `protocol="rest"` stays at one until the request window is over.

`stream-enabled: true` also delivers in milliseconds, but for a different reason, and the difference matters when
reading a log. Streaming does not release the request either. The orphan stays parked and keeps being counted; the
job is simply pushed to a registered stream before the parked request can claim it. Measured with streaming on the
worker which goes away and a plain poll on the one which survives, the job was swallowed all the same and arrived
after 20.1 seconds. With streaming on the surviving worker it arrived at once, orphan and all. So streaming hides
the case as long as some worker of that job type has a stream open, which for a restarting application is the
ordinary situation.

The same gauge is the way to tell this state apart from a slow cluster: a job type whose
`zeebe_long_polling_queued_current` is higher than the number of workers you have open has a request parked for a
client which is gone. It disappears within `request-timeout`, so a scrape interval of fifteen seconds or more will
usually miss it.

That is why the shutdown of a workflow module also waits for its workers to be released before the client goes
down, inside the same `shutdown-grace`. A restart pays up to the remainder of the request window for it, eight
seconds in those runs, and the application which starts next gets its first job right away. Two consequences worth
knowing:

- an ordinary restart takes a few seconds longer than it did, which is the price of the job. `shutdown-grace` keeps
  it bounded, and `PT0S` waives both this wait and the handler drain,
- a process which is killed rather than asked to stop cannot pay it. After a `SIGKILL` the request stays at the
  cluster, and a workflow started within the next ten seconds waits for its lock. Where restarts are fast and
  frequent, a shorter `job-timeout` for the affected tasks bounds what that costs. `prefer-rest-over-grpc: false`
  removes the case, `stream-enabled: true` keeps it from being felt, and both come at the price of what they decide
  otherwise: gRPC is not the transport the Camunda client recommends, and streaming wraps the execution slots in a
  second limit of `max-jobs-active`.

None of this is lost work. The job keeps its retries and reaches the handler the ordinary way, only later, and
whether the work runs a second time is what VanillaBP's delivery record answers.

**Every shutdown pays this, not only a shutdown which goes wrong.** A worker can report itself closed only after
its parked request comes back, and the cluster holds that request for `request-timeout`. So the wait is the normal
price of stopping, and how much of it you pay depends on where the shutdown lands in the request window: nothing
when the request has just come back, close to `request-timeout` when it has just gone out. Measured in the test
module of this adapter, with nothing in flight and nothing to drain, it was around ten seconds per test class.

The two keys decide it together, and shortening the wrong one does not help. `request-timeout` is what is being
waited for. `shutdown-grace` is only the ceiling on that wait, so setting it lower does end the shutdown sooner,
but only by giving up: the client then closes over a request which is still parked, which is the case the wait
exists to prevent. Lower `request-timeout` where restarts have to be quicker, and keep `shutdown-grace` above it.

### When the cluster says it is busy

A Camunda 8 cluster which cannot keep up rejects commands rather than queueing them. On gRPC that arrives as
`RESOURCE_EXHAUSTED`, on REST as HTTP 503 with the same name as its title, and nothing in the Camunda client repeats
either of them: its gRPC retry policy is off by default, and switching it on is a channel setting which does nothing
for REST, the transport this adapter prefers. Measured against a single node, 19.433 of 20.000 commands came back
rejected at the caller. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#9-what-a-job-command-may-repeat-and-how-long-it-may-keep-trying)

For everything VanillaBP sends after a commit that is survivable, because the outbox repeats it. The command a job
handler sends BACK to the cluster had nobody to repeat it, and that is the one which hurts: the completion of a task
whose work is already committed used to escape into the client's fail path, so a busy cluster cost the job one of its
retries. Under sustained load it walked a job into an incident although every attempt of it had succeeded.

The adapter repeats those commands itself now, all four of them: the completion of a job, the BPMN error of a
`TaskException`, the fail command and the lock renewal of an open asynchronous task. Two things bound the repetition,
and the tighter one decides.

The first is the job's remaining lock. That is the real deadline, and it is read from the job's own deadline rather
than from the configured `job-timeout`, which says how long the lock was granted for and not how much of it is left.
Retrying past it would hand the job to another worker while this one is still pushing.

The second is a count of five attempts, with waits of 50, 80, 128, 205 and 328 milliseconds between them: exponential
with a factor of 1.6, a tenth of jitter and a ceiling of five seconds the sequence never reaches. Those numbers are
the client's own, taken from its activation backoff so that backoff means one thing here and not two. Keeping the
whole sequence below half a second is the point of the small count: a waiting handler occupies one of the
`worker-threads` execution slots, and a slot which waits delivers nothing.

Once the bound is reached the adapter logs a WARN naming the job, the task and what stopped the retry, and then fails
the job exactly the way it did before. The retry changes how hard the adapter works to avoid that ending, nothing
about the ending itself.

The list of answers the adapter treats as permanent is short: HTTP `400`, `403`, `405` and `501` with their gRPC
equivalents `INVALID_ARGUMENT`, `PERMISSION_DENIED` and `UNIMPLEMENTED`, a task id which is not a number, and a job
which is gone (HTTP `404`, gRPC `NOT_FOUND`). Everything else is repeated, backpressure and every other 5xx included,
because a repetition can only cost time. The gone job is the interesting entry. A redelivery whose twin completed the
job first is an ordinary at-least-once event which the adapter tolerates with a WARN, and hammering five commands at
a job which no longer exists would make a storm out of it. The same list decides what the outbox repeats, so the two
directions cannot drift apart. The outbox adds two answers to it and adds them for the start alone, see
[when a start is refused for good](#when-a-start-is-refused-for-good).

A shutdown ends a retry immediately. While the workflow module is going down the job is left to its lock instead of
being failed (see [above](#a-restart-while-work-is-in-flight)), and a retry loop must not hold the drain up either.

What this deliberately does not do is switch the client's gRPC retry policy on. Its configuration resource does
resolve on a plain class path and inside a `java -jar` fat jar, but not when the client is loaded by a child class
loader, which is exactly what a Spring Boot executable jar does. The client then logs one INFO and keeps reporting
that the policy is enabled. Even where it resolves it would help on gRPC only, so the adapter leaves it off and
repeats the commands it knows about instead.

### When an environment variable overrules all of this

The Camunda client reads a set of `CAMUNDA_*` variables (and their legacy `ZEEBE_*` names) and applies them over
everything the configuration above set. The adapter leaves that switched on, because it is the only way to reach a
client option VanillaBP does not model yet. What it no longer does is stay quiet about it: after the client is
built, the adapter compares what it configured against what the client reports and logs a WARN naming every value
a variable changed, with the variable, the property key and both values. Credentials are never compared and never
appear in that message.

## Boot behavior

Every configured adapter instance's connection configuration is validated **at startup**:

- **no cluster address** (self-managed, and the protocol the client talks has no address) → the adapter connects to
  the local cluster, a cluster on your own machine. It uses the address where Camunda's docker compose of your
  release line publishes the cluster, see the table below. The start goes on and logs a WARN which names the
  address, says that it matches the docker compose of this line, and names the key which changes it (e.g.
  `vanillabp.adapters.myengine.rest-address`). The adapter opens its workers on that cluster like on any other, so
  on the 8.10 line it also needs [`job-lease`](#a-job-somebody-else-holds);
- **inconsistent** (e.g. `mode: saas` without `cluster-id`) → the boot FAILS naming the missing keys, unless the
  adapter is nowhere first in any prioritized-adapters list and its `deployment-failure` policy is `warn`. Then
  the application boots degraded with a warning, because during a migration the old BPMS must not block the boot;
- **fully configured** → the client is built eagerly at startup (building never contacts the cluster). What
  happens when the cluster is not answering yet is [below](#a-cluster-which-is-not-there-yet).

The start of an application without a cluster address looks like this:

```
Camunda 8 adapter 'myengine' has no cluster address, so it connects to the local cluster at 'http://localhost:8080'. This address matches Camunda's docker compose for 8.10. Set 'vanillabp.adapters.myengine.rest-address' to connect to another cluster.
Camunda's docker compose for 8.10 takes host port 8080, so this application needs another port. Set 'server.port' to pick one.
For Camunda 8 SaaS, set 'vanillabp.adapters.myengine.mode' to 'saas' and add 'vanillabp.adapters.myengine.cluster-id', 'vanillabp.adapters.myengine.region', 'vanillabp.adapters.myengine.client-id' and 'vanillabp.adapters.myengine.client-secret'.
If your cluster asks for credentials, configure them under 'vanillabp.adapters.myengine.auth'. Without it the adapter sends none.
```

The address of the local cluster depends on the release line:

| Line | REST | gRPC |
|---|---|---|
| 8.8 | `http://localhost:8088` | `http://localhost:26500` |
| 8.9 | `http://localhost:8080` | `http://localhost:26500` |
| 8.10 | `http://localhost:8080` | `http://localhost:26500` |

On 8.9 and 8.10 Camunda's docker compose takes host port 8080. That is also the default port of Spring Boot and
Quarkus, so an application on the same machine needs another port. The second line of the warning above says so when
the client talks REST. It names `server.port` on Spring Boot and `quarkus.http.port` on Quarkus. On 8.8, and with
gRPC, that line is missing.

Version 1 used the defaults of the Camunda client, `http://0.0.0.0:8080` and `http://0.0.0.0:26500`, where neither
`camunda.client.rest-address` nor `camunda.client.mode` was set. If your application relied on them and your
cluster listens elsewhere, set `rest-address` or `grpc-address`.

Messages name property KEYS only. Values, especially credentials like `client-secret`, are never echoed. Using a
degraded adapter at runtime keeps a guiding failure message as a backstop.

### A cluster which cannot be searched

Everything the connection checks above look at is configuration, so they run before anything is reached. Whether
the cluster answers a SEARCH is a question for the cluster itself, and it is asked while a workflow module deploys,
after the start has waited for its cluster. A cluster which refuses ends the boot there, with a message naming both
reasons and both ways out, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).
The order matters: a cluster which is merely booting alongside your application answers nothing yet and must not
be mistaken for one which refuses, which is why the wait comes first and the question after it.

The `deployment-failure` policy above applies to this refusal like it does to a failed deployment, which is what
lets an application migrate AWAY from a cluster like that: the new BPMS serves the workflows, the old adapter warns
and serves nothing. The next start then asks for one more property, because an adapter which deployed nothing
cannot answer the BPMS election either: a workflow module serving both adapters needs
`vanillabp.workflow-modules.<id>.election.guessing-adapters: ACCEPTED`, and the message naming it comes from
VanillaBP's own election check.

### A cluster which is not there yet

Building the client contacts nothing, so an application boots past a cluster which is down. What
does not get past it is the deployment: the BPMN resources of every workflow module are deployed
while the application starts, and a cluster which cannot be reached ends the start.

Since the commonest reason for that is a cluster booting together with the application, the start
waits for it. Before the first round it makes - the tenant check, the deployment, the question
whether the cluster can be searched, the version queries of the startup check, all of which fail
together while a cluster is still coming up - the adapter asks for the cluster's topology and
gives it `startup-wait` to answer. Waiting once covers all four rounds; repeating one of them
would have covered one.

While it waits you are not left guessing. One line falls before the first attempt:

```
INFO  Camunda8[myengine]: waiting for cluster http://localhost:8080 for PT10M ...
```

and one every few seconds after it, carrying the time gone and the cluster's last answer:

```
INFO  Camunda8[myengine]: still waiting for cluster http://localhost:8080 - PT10S of PT10M gone, last answer: java.net.ConnectException: Connection refused
```

That last part is the reason the ten minutes are affordable. A wrong address says "connection
refused" or "unknown host" in the first line it writes, so nobody sits out a deadline to find out
what a typo did. An answer the cluster is going to repeat - a rejected request, a tenant it
refuses - ends the start at once rather than at the end of the wait. And when the deadline does
pass, the start ends naming the address, how long it waited and what the cluster last said.

Set `startup-wait: PT0S` where you want the old behaviour, a start which fails on the first round
it cannot make. A pipeline asserting that a start fails fast against a cluster which is
deliberately absent wants exactly that.

A cluster which breaks down in the MIDDLE of a deployment still ends the start, and that stays as
it is: this is not a cluster coming up, it is one going down.

## Several clusters side by side

The same type may be configured under several ids (an old and a new cluster during a migration), and they have to
address DIFFERENT systems, otherwise VanillaBP's BPMS election would ask the same cluster twice. What "different"
means is decided by this adapter:

- **self-managed:** a different `rest-address` (respectively `grpc-address`), or the same address with different
  credentials, which is how one cluster serves two applications with separate accounts,
- **SaaS:** a different COMBINATION of `cluster-id` and `client-id`. Addressing ONE cluster with two different
  OAuth clients is a legitimate setup (separated permissions or quotas per workflow module), so the client id
  counts as a distinction,
- additionally a different `tenant-id` makes two ids distinct (different multi-tenancy tenants of one cluster).

Two ids whose relevant keys are identical fail the boot with a guiding message naming the key to change.

## What an operator gets to see

Everything VanillaBP measures for every BPMS is described in
[Observability](https://github.com/vanillabp/adapter-platform-integration/wiki/Observability): the delivery
counters, the delivery timer, the outbox and the MDC keys around every delivery. This adapter adds meters which
only make sense for Camunda 8 and a health check of its own, and it says in the log when a task probe finds
nothing and when a start cannot happen at all.

### When a task is unknown to the cluster

Before VanillaBP completes or cancels a task it asks this adapter whether the cluster still has it, and the answer
"no" ends the call with a `WorkflowNotFoundException` right away: a task is an exact question, so there is no
waiting for the query API to catch up. The adapter writes one INFO line whenever it gives that answer, and the line
says which of the two reasons it was. Either the cluster reports the key in another scope, which is what happens
when a second adapter id addresses the same cluster, and the line names the scope it reported next to the scopes
this adapter asked about. Or the cluster refused the probe's own command, and the line names the code and the
reason it refused with. That line is the first thing to read when a push or a completion fails with a task nobody
can find any more.

### When a start is refused for good

`startWorkflow` commits your aggregate and hands the start to the outbox, which sends it to the cluster after the
commit. Most answers of a cluster are worth another attempt, so the outbox repeats the start until the entry is
blocked. Two of them are not, and for those the adapter blocks the entry after the first attempt:

- the cluster does not hold the process. Your workflow module was deployed somewhere else, or this application talks
  to a cluster which never received it;
- the model has no plain start event. Somebody changed it to start on a message or on a timer while your code still
  calls `startWorkflow`.

Neither of them passes while your application waits, and the start would otherwise be repeated for hours before the
entry blocks anyway. What you get instead is one ERROR naming the workflow, the aggregate and what the cluster
answered, and a blocked outbox entry beside a committed aggregate whose workflow does not exist. Deploy what is
missing, or call the workflow the way the model now asks for it, then let the entry run again.

The same answers mean something else for every other operation, and they keep being repeated there: a read which is
ahead of the exporter, and a message which was published before and still lives.

One case is not covered. Over gRPC (`prefer-rest-over-grpc: false`) a model without a plain start event still costs
the full row of attempts, because the answer that cluster gives could not be measured. The process which is not
deployed is recognised on both transports.

### The meters this adapter adds

They appear where your application brings Micrometer, next to the platform's own, and nothing configures them.

| Meter | Type | Tags | What it answers |
|---|---|---|---|
| `vanillabp.camunda8.jobs.activated` | counter | `adapter`, `job.type` | how many jobs the client fetched from the cluster for this worker |
| `vanillabp.camunda8.jobs.handled` | counter | `adapter`, `job.type` | how many of them it handed to a handler |
| `vanillabp.camunda8.execution.slots.configured` | gauge | `adapter` | how many handlers this adapter may run at once (`worker-threads`) |
| `vanillabp.camunda8.execution.slots.in.use` | gauge | `adapter` | how many of them are running right now |
| `vanillabp.camunda8.jobs.waiting` | gauge | `adapter` | how many activated jobs wait for a free slot |
| `vanillabp.camunda8.execution.oldest.seconds` | gauge | `adapter` | how long the oldest running handler has been running |
| `vanillabp.camunda8.execution.overdue` | gauge | `adapter` | how many handlers ran longer than the `job-timeout` of their task and lost the lock of their job |

The counters come from the client's own metrics hook, so they count what the client did before VanillaBP saw
anything. The gap between activated and handled is the queue in front of your execution slots. The `job.type` tag is what the
worker subscribes to, so it is the SCOPED job type wherever
[name-clash avoidance](#keeping-workflow-modules-apart) prefixes it.

The five gauges are the picture worth having open during a load test. Slots in use sitting at the configured
number while jobs wait means the application is the bottleneck, and raising `worker-threads` is the answer.
Slots idle while the delivery counter of the platform stays flat means the cluster has nothing for you, or the
workers are not subscribed to what it has. Slots in use at the configured number next to an overdue handler is
neither, it is [a handler which never returns](#a-handler-which-never-returns), and it is the pair to alert on.

All five are there in both execution models, the adapter owning the executor in each of them. An adapter which
booted degraded has no client and therefore no executor; there only
`vanillabp.camunda8.execution.slots.configured` is published and the other four are absent rather than guessed.

None of these seven costs anything to read. The counters are incremented by the client as it works, and the gauges
read what this adapter holds in memory, so what you collect is the value at that instant however often you
collect it. That matters because VanillaBP promises it generally: a metric whose value would cost a query is held
for `vanillabp.metrics.gauge-cache` instead of being measured on every collection, which is described under
[looking is free](https://github.com/vanillabp/adapter-platform-integration/wiki/Observability#looking-is-free).
Nothing of this adapter needs that holding today.

### The health check

The adapter contributes to the health endpoint of your platform under the name `vanillabp`, as every VanillaBP
adapter does. What it does is ask the cluster for its topology, which is the cheapest question a Camunda 8 cluster
answers and the same one Camunda's own Spring Boot starter asks.

Three answers are possible:

- **UNKNOWN** while a SaaS connection is not configured yet, or while `health-timeout` is `PT0S`. An application
  which booted degraded on purpose must not be reported as an outage on top of it, so this does not make the
  endpoint unhealthy. An adapter without a cluster address is not in this group: it asks the local cluster, so it
  answers UP or DOWN like any other.
- **UP** when the cluster answered, with its gateway version, the number of brokers and the number of partitions
  next to the address.
- **DOWN** when it did not answer within `health-timeout` or answered with an error, with the reason next to the
  address.

Every answer names the adapter id and the address, so the endpoint alone tells you which cluster is meant.

## The versions this cluster still holds

The [startup check of older versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#the-versions-your-bpms-still-holds)
asks the cluster which versions of a process it holds, reads the model of each older one
and counts the workflows still running on it. All three are searches, which is one of the
reasons this adapter requires a cluster it can search, and they are the reason a start asks
as many questions on the last day as on the first.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#13-a-start-asks-the-cluster-for-numbers-and-asks-as-many-of-them-on-the-last-day-as-on-the-first)

That model is read for more than the tasks of a version. The elements which can put a second token into a running
workflow come from it too, so the warning about two branches writing one workflow aggregate reaches an older
version whose parallel gateway your newest model no longer has. Those workflows run longest of all, which is why
a warning read off the model you deploy today missed exactly the case which lasts.

Deleting a process definition ends what is reported about it. Camunda 8 does not really
remove a deleted definition, it marks it `DELETED` and keeps answering searches with it,
so this adapter asks for definitions in the state `ACTIVE` only
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#15-the-adapter-sees-process-definitions-in-the-state-active-and-no-others).
Deleting the version nobody serves any more is therefore a remedy which works, from the
next start on.

### A process id you declare without a model

Renaming a BPMN process leaves its old id in the cluster, with every version ever deployed under it and with the
workflows still running on them, and
`@WorkflowService(secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "<old id>"))` is how your application says
that it answers for both names. Whether those workflows keep running depends on one thing here: the name their jobs
carry.

Under `by-adapter` and under `none` a job type is the plain task definition, so the workers of the processes you
deploy fetch the jobs of the old id like any other and there is nothing to do. Under `use-prefix` a job type is
`<module>__<process>__<task>`, which means the jobs of the old id are named after the OLD id. The adapter opens one
more worker per name they carry: it asks VanillaBP which ids your module declares without a model and which task
definitions your `@WorkflowTask` methods serve for each of them, and composes the job types the way the deployment
composed the ones it deployed. The log of every start says which workers were opened for which declared id, or that
none were needed.

Composing those names is not the same as reading them off the models the cluster holds, and composing is what the
adapter does today.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#19-the-workers-of-a-declared-process-id-are-composed-from-what-the-application-serves)
What that costs shows in two places you want to know about before you delete the old BPMN file.

A `@WorkflowTask(id = "Activity_approve")` method names no task definition, and composing a job type from an element
needs the model, so those workflows are not reached at all. The start reports it and names the two ways out: wire
the method by `taskDefinition`, or keep deploying the old model under its old id until its workflows have ended. A
multi-instance task of the old model is the second case: `@MultiInstanceElement` and its siblings are answered from
the elements of the models your module deploys, and this one is not among them, so keep both models deployed while
such a workflow runs.

Those workers also fetch every variable rather than the derived list a worker of a deployed process asks for, for
the same reason. It costs bandwidth, nothing else.

A `@WorkflowStartedByBpms` method you keep for the old id is judged as well, and it has to be: nothing wires that
id while your application boots, so without the cluster's help such a method is judged by nothing, while the
cluster may fire the old model's timer every day. The adapter reads the start events of the versions the cluster
holds under the declared id and hands them to VanillaBP, which says out loud where no held version starts on the
event your method names. Where the cluster cannot be asked, the start says nothing about it rather than complaining
about a model nobody read.

The whole recipe for a rename, including how you learn that the last workflow of the old id has ended, is
[Renaming a BPMN process](https://github.com/vanillabp/adapter-platform-integration/wiki/Renaming-a-BPMN-process).

Which cluster APIs all of this uses, and what each of them is for, is listed on [Cluster APIs](Cluster-APIs).

## Native images

The Quarkus extension builds into a native image, and there is nothing to configure for it:

```bash
mvn package -Dquarkus.native.enabled=true -Dquarkus.native.container-build=true
```

The extension registers what the deployment needs in an image: the BPMN parser's message bundles and schemas, the
gRPC providers behind the service loader, and the types Jackson builds the cluster's answers from. Each of those was
a stack trace at the first boot of an application until somebody named it, so the adapter's pipeline does not stop at
a successful image build - it runs the binary against a real cluster on every push. Measured on 2026-08-25 against
the 8.9 line: Mandrel 25.0.4 produced a 101 MB binary in one and a half minutes on twelve cores.

Configuration is read when the binary runs, not when it is built. Everything under `vanillabp.*` reaches the
running binary - as a system property, as an environment variable, and out of a profile section of a configuration
file inside the image, with `-Dquarkus.profile=<name>` on the binary. What stays fixed is Quarkus' own build-time
configuration, which is why Quarkus warns when the profile of the run differs from the profile the image was built
with: *the profile 'prod' used to build the native image is different from the runtime profile*. So one image serves
several clusters or tenants, and only a profile which changes what Quarkus decides while building - a datasource
kind, an extension - needs an image of its own.

One thing an image cannot do is documented as a
[deviation](Deviations#a-native-image-decodes-gzip-and-deflate-only): the HTTP client's optional compression
libraries are not part of it.
