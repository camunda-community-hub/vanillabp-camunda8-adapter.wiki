Two things have to fit for this adapter: its properties and your BPMN (Business Process Model and Notation) model.
The first two sections cover what an application needs to run at all: the address of your cluster and its
credentials. Everything after them has a default which works, so read on when you have a reason. One key has no
default: on the 8.10 line the boot ends without [`job-lease`](#a-job-somebody-else-holds).

On Spring Boot your IDE knows these keys: the adapter's jar describes each of them, so the IDE offers them in
`application.yaml` and marks a key it does not know. Under the adapter id `camunda8` it also shows a description and
the default of each key.
Which file the IDE completes them in, and what to do where it does not, depends on the plugin. The platform
wiki says it for
[Spring Boot](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#what-your-ide-completes)
and for [Quarkus](https://github.com/vanillabp/adapter-platform-integration/wiki/Quarkus-integration#what-your-ide-completes).

Looking for a key you had in VanillaBP 1? It is still documented, in the migration guide of the platform wiki:
[Migrating from VanillaBP 1 to 2](https://github.com/vanillabp/adapter-platform-integration/wiki/Migrating-from-version-1#key-by-key).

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
   Every timing key of the workers, what each one decides, where a task-scoped value applies, and which tasks are
   retried.
1. [Boot behavior](#boot-behavior)<br>
   What the adapter does with a cluster which cannot be searched, and with one which is not there yet.
1. [Several clusters side by side](#several-clusters-side-by-side)<br>
   Two adapter ids of this type in one application, and what two ids on one cluster cost.
1. [What an operator gets to see](#what-an-operator-gets-to-see)<br>
   The line a task nobody finds any more leaves behind, what an incident says, how to find a workflow which waits
   for a job nobody fetches, the outbox entry a refused start ends in, the meters
   this adapter adds and the health check which asks the cluster.
1. [The versions this cluster still holds](#the-versions-this-cluster-still-holds)<br>
   What the boot asks about older process versions, and how to stop it asking about the ones you retired.
1. [Native images](#native-images)<br>
   What the adapter registers for a native build, and what it costs.

## Connecting to a cluster

Each adapter instance reads its cluster connection from its own configuration block, `vanillabp.adapters.<adapter-id>.*` (see
[Configure the adapters](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-adapters)).
The adapter ID names an adapter *instance*. You may configure the same type several times with different ids.
That is the main migration case, for example an old on-prem cluster and a new SaaS cluster side by side.

| Property | Applies to | Required | Description |
|---|---|---|---|
| `vanillabp.adapters.<adapter-id>.type` | both | only if the id is not `camunda8` | must be `camunda8`; defaults to the adapter id |
| `vanillabp.adapters.<adapter-id>.mode` | both | no (default `self-managed`) | `self-managed` or `saas` |
| `vanillabp.adapters.<adapter-id>.rest-address` | self-managed | no (default: the local cluster, `http://localhost:8088` on 8.8, `http://localhost:8080` on 8.9 and 8.10) | REST API address, e.g. `http://camunda:8080` |
| `vanillabp.adapters.<adapter-id>.grpc-address` | self-managed | no (default: the local cluster, `http://localhost:26500`) | gRPC address, e.g. `http://camunda:26500` |
| `vanillabp.adapters.<adapter-id>.prefer-rest-over-grpc` | self-managed | no (default `true`) | use the REST API (recommended) or gRPC |
| `vanillabp.adapters.<adapter-id>.cluster-id` | saas | yes | SaaS cluster ID |
| `vanillabp.adapters.<adapter-id>.region` | saas | yes | SaaS region |
| `vanillabp.adapters.<adapter-id>.client-id` | saas | yes | OAuth client ID |
| `vanillabp.adapters.<adapter-id>.client-secret` | saas | yes | OAuth client secret |
| `vanillabp.adapters.<adapter-id>.accept-unscoped-identifiers` | both | no (default `false`) | states that your identifiers are unique across all workflow modules, which silences the WARN logged while the mode `none` applies |
| `vanillabp.adapters.<adapter-id>.tenant-id` | both | no | names the multi-tenancy tenant used by the mode `by-adapter` (default: the workflow module id). Configuring it while no level uses `by-adapter` fails the boot, because the deployment would ignore the name. It puts every workflow module into ONE tenant, so two modules bringing a BPMN process of the same id end the boot - see [keeping workflow modules apart](#keeping-workflow-modules-apart) |

Example (self-managed):

```yaml
vanillabp:
  prioritized-adapters:
    - myengine
  adapters:
    myengine:
      type: camunda8
      mode: self-managed
      job-lease: do-not-use
      rest-address: http://localhost:8080
```

## Proving who you are

A self-managed cluster with its authentication switched on is the normal case, not the exception. Everything this
adapter does goes over that connection: the deployment at startup, the command which starts a workflow, the
activation request of every worker and the completion of every job. An adapter which sends no credentials can do
none of this on such a cluster. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#10-authentication-belongs-to-the-connection-not-to-a-workflow)

The credentials of an adapter instance live in one block, `vanillabp.adapters.<adapter-id>.auth.*`. It has no per-module or
per-workflow level, because a credential belongs to the connection rather than to a workflow.

| Property | Scope | Default | What it decides |
|---|---|---|---|
| `auth.method` | adapter | detected from the keys which are set | `none`, `basic` or `oidc`. Leaving it out is fine for a configuration which names its credentials: a user name detects `basic`, a client id detects `oidc`, a SaaS adapter is `oidc` through its connection keys, and nothing at all is `none`. The adapter logs which one it picked next to the address. An unnoticed `none` is exactly how a cluster stays unreachable while nobody is told |
| `auth.username` | adapter | none | the user of the method `basic`, the account the cluster knows |
| `auth.password` | adapter | none | its password |
| `auth.client-id` | adapter | the SaaS `client-id` | the OIDC (OpenID Connect) client requesting the token. In SaaS mode the connection keys already are that client, so this is only for a setup which wants another one |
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

Every path is checked while the application boots. A missing file fails the boot and names the key, instead of
failing much later on the first token request. In a container this catches a forgotten mount. Nothing about
credentials reaches a log line, not even their length, so a message about them names keys and never values.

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

Only the cluster knows whether it wants credentials, so the boot cannot check this. Instead, the first refused
request logs one message per adapter id. It names the method in use and the YAML which would replace it.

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

This is the cluster's own basic authentication. Camunda offers it for development and for installations without an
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
`zeebe.camunda.io` as the audience. The rest of the `auth` block applies to SaaS as well. That is how a SaaS
deployment sets the credentials cache or the timeouts.

### Transport security

`auth.ca-certificate-path` names the certificate authority the cluster's TLS certificate is verified against, and
[`override-authority`](#timeouts-and-worker-settings) names the host the certificate is checked for where the
gateway answers under a different name. Both are independent of the method.

No method sends a client certificate on the CLUSTER connection, because the Camunda Java client cannot send one.
None of the supported release lines offers a keystore for the client's own gRPC or REST connection: not through the
builder, not as a client property, not as an environment variable. The keystore and truststore keys of the `auth`
block are the ones the client does have, and they belong to the request against the identity provider.

### What the environment still decides

The Camunda client reads `CAMUNDA_*` variables and applies them over everything the application configured, and
this adapter keeps that switched on and [reports what it changed](#timeouts-and-worker-settings). Credentials work
a little differently, and this changes the behaviour of a deployment which relied on these variables.

`CAMUNDA_CLIENT_ID` with `CAMUNDA_CLIENT_SECRET`, and `CAMUNDA_BASIC_AUTH_USERNAME` with
`CAMUNDA_BASIC_AUTH_PASSWORD`, make the client build a credentials provider by itself, but only while the
application set none. This adapter sets one, so those variables no longer decide HOW an adapter authenticates.
Where they belong to the configured method, they still overrule the configured value, so
`CAMUNDA_BASIC_AUTH_PASSWORD` still replaces the password of a `basic` adapter. What no longer happens is this: two
variables in the environment turn an adapter configured as `none` or `basic` into an OIDC client.

The one exception keeps existing deployments running. An adapter which authenticates with `none` and finds
credentials in its environment sets no provider at all, so the client builds its own from those variables exactly
as before. The startup line says so. Move the values into the `auth` block, and the configuration describes the
application again.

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
same file, and which you marked with `vanillabp.workflow-modules.<workflow-module-id>.workflows.<bpmn-process-id>.implemented-externally: true`,
is deployed as you modelled it: the adapter writes no listener, mapping or correlation key into it, opens no worker
for it and runs no check on it ([a process nobody claims](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-somebody-else-serves)).

- **A job type has to be a name. Where it is an expression, your application says so at boot.** Camunda 8 lets
  you write a FEEL expression (Camunda's expression language) where a name belongs, and a job type is one of those
  places: the `type` of a `zeebe:taskDefinition` and the `type` of a listener you modelled may both start with `=`.
  Here neither of them may. A job type is the name a worker subscribes to. VanillaBP opens one worker per job type
  it reads out of your model, and it subscribes exactly the string the model says. The cluster evaluates such a
  job type and creates the job under the result, so the worker waits for a name no job ever carries. And where
  Camunda does not evaluate the attribute, no `@WorkflowTask` method can be named after an expression either. So a BPMN
  process which one of your `@WorkflowService` classes claims and which names a job type this way does not deploy,
  and the message names the attribute, the element and the expression you typed. Write a fixed name and a
  `@WorkflowTask` method of that name, and let the method branch on the workflow aggregate it is handed where the
  work differs from workflow to workflow. Where another runtime answers that job, give the ELEMENT a
  `zeebe:modelerTemplate` and allow such elements (see below). Then nothing here asks about its job type. A BPMN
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
  manages it. Only the shape of the element counts. Nothing asks whether some worker on your cluster would fetch
  the job, because your model already says who serves the task. The element is refused, not left alone, because
  of what this shape would cost you. The cluster hands out a job of type `io.camunda.zeebe:userTask`, and this
  version opens no worker for that job type. So a workflow which reaches such an element stays there, with no
  incident, until something takes the job ([a job nobody fetches](#a-job-nobody-fetches)). Nothing tells your
  application about the task. And `completeUserTask` cannot complete
  it, because such a task hands out a job key while the cluster expects a user-task key. So the
  deployment refuses a BPMN process which one of your `@WorkflowService` classes claims and which carries such an
  element. That class says your application stands in for the process. The message names the process, the
  elements, which of the two shapes each of them is, and the ways out: make the user task a Camunda-managed one
  whose external form reference names the task definition of your `@WorkflowTask` method, or take the element out
  of the model. Where a worker of your own serves the element, give it a `zeebe:taskDefinition` naming that
  worker's job type, and the check skips it. The element is then yours to serve and no longer a VanillaBP user
  task, so nothing notifies you about it and nothing completes it. A BPMN process none of your classes claims is
  not looked at. The message says how many tasks are open on the elements right now. That number comes from the
  cluster's search index. It counts the jobs of the element's job type which the index has not yet seen end, so it
  falls to zero as the tasks are worked off. The plain total of that search never did, because the index keeps a
  job after it is over. The number is close but not exact. An exporter feeds the index, and the index runs behind
  the engine. So a task which finished a moment ago can still be counted, and one which opened a moment ago can
  still be missing. If the cluster is not up yet, you get no number at all, and the message says so instead of
  writing a zero. For a search which finds both shapes, look for `bpmn:userTask` elements whose
  extension elements hold no `zeebe:userTask`.
- **Message subscriptions are injected.** Camunda 8 matches a message to a workflow by a correlation key, and the
  model has to say where that key comes from. So at deployment the adapter injects the expression
  `=<aggregate-ID variable>` into every message subscription which has none. An expression you modelled yourself
  stays untouched, which is why version-1 models deploy unchanged. Where you use
  [correlation ids](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation#correlation-ids-several-occurrences-of-the-same-message),
  model the expression explicitly: the id becomes the message's correlation key, and the injected default targets
  the aggregate ID. Without an id, every waiting occurrence of that message name in the workflow subscribes with the
  same correlation key, the aggregate's ID. The cluster then decides which of them gets the published message.
  Where more than one can wait at once, pass a correlation id instead of relying on that decision.
  The injected expression points at the aggregate of a process your application serves. A BPMN process which none
  of your `@WorkflowService` classes claims has no aggregate, so nothing is injected there. But Camunda 8 accepts
  no message catch element whose message has no `zeebe:subscription`. It rejects the whole file, including the
  process you do serve. Model the correlation key of that message yourself, or take `isExecutable` off a process
  nothing is meant to run. VanillaBP does not write a stand-in into a process it does not serve. It leaves it to
  the cluster's message to say what is missing. A process nothing serves deploys with the rest of the file if its
  message has a correlation key. What such a process costs you is written down
  [on the platform's page](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-in-the-file-which-nothing-serves).
- **Connectors are elements VanillaBP does not serve, and you have to say so.** An element the Camunda Modeler
  built from an ELEMENT TEMPLATE carries the attribute `zeebe:modelerTemplate`, and a connector is the most
  common kind of such an element. VanillaBP ignores that attribute unless
  `vanillabp.adapters.<adapter-id>.allow-connectors` says otherwise. The reason: you also write element templates for your
  own plain job-worker tasks, and skipping those would leave a task your application serves without a worker.
  With the switch on, every element carrying the attribute AND a `zeebe:taskDefinition` is left to the
  runtime which owns it: no `@WorkflowTask` method is asked for, no worker is opened for its job type, and
  its job type is deployed as you wrote it, whatever name-clash-avoidance mode you chose. That type names a
  runtime somebody else deployed for the whole cluster, and it never belonged to your workflow module. A
  Camunda-managed user task built from a template stays wired, unlike in VanillaBP 1:
  a template on a user task presets an assignee or a form and says nothing about who serves the task, so
  passing it over would only cost you its notifications and `completeUserTask`. The switch covers the elements
  which carry a task definition, and every OUTBOUND connector does. An INBOUND connector on a start event or a
  catch event carries none and correlates through a message name instead. So this version treats it like any
  other message element and leaves it in your model as it is. What a connector costs you is a WARN on every boot, see
  [the property](#timeouts-and-worker-settings) and
  [what VanillaBP does not do for such an element](Deviations#an-element-another-runtime-serves-is-not-checked).
- **A listener you modelled is served only where you say so.** A `zeebe:taskListener` of a
  Camunda-managed user task and a `zeebe:executionListener` of any element both name a job type, and that
  job type is the task definition a `@WorkflowTask` method names, so nothing has to be rewritten for a
  method to find its listener. VanillaBP 1 served the task listener of a user task without telling you, and
  never served an execution listener. This version serves both where
  `vanillabp.adapters.<adapter-id>.allow-listeners` says so. While that key is off, a model carrying such a listener
  does not start your application. Served means: a `@WorkflowTask` method of yours names the listener's job
  type, through its TASK DEFINITION. `@WorkflowTask(id = ...)` names the element, and one element may carry a
  task and a listener at once. The refusal is on purpose. Without a method there is no worker for the job
  type. The cluster creates the job anyway, and the workflow stops right there with no incident and no
  message ([a job nobody fetches](#a-job-nobody-fetches)). **A listener whose job type no method of yours names does not deploy
  either, where one of your `@WorkflowService` classes claims the process.** That class says your
  application stands in for the process, and a job nobody answers breaks that promise. Where such a job IS
  answered elsewhere, for example by a worker you run beside this application, write
  `implemented-externally: true` for it in your configuration, named by the job type or by the element id
  ([a task something else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves)).
  A listener on a job element built from an element template (a connector) belongs to the runtime which
  owns the element. It is named in a WARN instead. On a user task a template does not count, because the
  Camunda Modeler sets one there to preset a form or an assignee. A process none of your classes claims
  is not looked at. You can set the key per adapter, per workflow module and per workflow. The most
  specific configured value wins in both directions, see
  [the property](#timeouts-and-worker-settings). A job type starting with `io.vanillabp.` belongs to
  VanillaBP or to one of its extensions and is none of this: those listeners are served whatever you
  configure.<br>
  With the key on, one method serves one event of one element. The wiring knows the event; the method does
  not. A `@TaskEvent` parameter receives `CREATED` for every listener, whatever the listener's own
  event is, because `TaskEvent.Event` has no value for `creating`, `assigning`, `updating`, `completing` or
  `canceling`. Where a method has to tell two events apart, model two listeners with a job type each and
  write a method per job type, and let those methods name the job type: `@WorkflowTask(id = ...)` names the
  element and cannot tell two listeners of it apart. Two listeners of one element under ONE job type stop your
  application from starting, and so does a method declaring `@TaskId`. The message names the element and the
  way out. A listener job is completed the moment your method returns, so its task can never stay open.
  `TaskException` has nothing to route either, because the cluster is in the middle of its own transition while
  the listener job runs. A method throwing it gets a message which says so, instead of an incident which says
  nothing.<br>
  Two things are worth knowing before you model one. What your method may write into the process instance
  depends on the listener. An execution listener on `end` completes the way a task completes: what your
  method changed in the workflow aggregate reaches the instance, so a gateway behind the element decides on
  it. An execution listener on `start` writes nothing there, because the cluster would keep those values
  local to the element. There they hide the process variables of the same name and swallow what the
  element's own task writes under that name. Where something has to be written, model a task of the process.
  A task listener writes nothing either, because the cluster refuses a completion carrying variables, and its
  refusal names its issue 23702. In these two cases your application keeps the change, and the cluster
  learns of it at the next real sync point of that workflow. The
  [Camunda 7 adapter](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration#listeners-somebody-modelled)
  writes in the engine's own transaction for every listener, which matters for a module meant to run on
  both. And under
  [`name-clash-avoidance: use-prefix`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided)
  a served listener's job type is prefixed with the workflow module id like every other task definition,
  because that is what it has become. A connector's job type is not prefixed, and neither is a listener's job
  type which no method of yours names: both name something this application does not own. One placement is
  refused whatever the key says: a `start` execution listener on a start event, because the cluster refuses the
  whole file over it. Use `end` there, which is what VanillaBP attaches to a start event itself.
- **An ad-hoc subprocess runs the activities somebody picked, and who picked them is up to you.** The element
  holds activities without sequence flows between them, and *Active elements collection*
  (`zeebe:adHoc activeElementsCollection`) is a FEEL expression naming the ids of the ones to run. It is
  evaluated once, when the workflow enters the element. VanillaBP shares the attributes of your workflow
  aggregate with every command it sends, and a collection travels as a list. So a `List<String>` attribute holding
  element ids is all the model needs. Nothing else is required of you: the activities inside are ordinary
  tasks with ordinary `@WorkflowTask` methods behind them, and there is no method for the subprocess itself.
  VanillaBP cannot see who filled that attribute: a person answering a user task, a decision table the cluster
  evaluated and wrote into a variable, or a model provider. One thing the boot does say: activating more than one
  activity puts more than one token into your workflow, and two tokens are
  [two writers on one aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#two-writers-on-one-aggregate).
  So the adapter names the element among the sources of a second token. It does so however short the list looks,
  because the list is data, not model. A workflow aggregate with a version attribute stays quiet; one without gets
  the warning of that check. The other flavour, where the element itself carries a `zeebe:taskDefinition` and a
  worker decides round by round which activities to activate, is
  [not served](Deviations#the-job-worker-flavour-of-an-ad-hoc-subprocess-is-not-served): a BPMN process one of
  your `@WorkflowService` classes claims and which carries such an element does not deploy, and one none of
  them claims gets a WARN. An element built from an element template is left alone there. The Camunda AI agent is
  such an element: a connector runtime fetches that job, and VanillaBP serves the activities it picks as tools.
- **A correlation is checked against the MODELS before your transaction commits**, not against a subscription.
  The message name has to be declared by a BPMN model of the workflow module. It does not matter which
  application version deployed that model. The check first reads the models of the current deployment. Where the
  name is not among them, it reads the models the cluster holds for every BPMN process id the application
  declares, including the old id of a
  [renamed process](https://github.com/vanillabp/adapter-platform-integration/wiki/Renaming-a-BPMN-process).
  So a workflow waiting for a message which only its old model declares gets it. A name which NO model declares
  still fails where you called `correlateMessage`, and that catches the typo and the message renamed in the
  model. Before it fails, that call reads the cluster once more, so a version another node deployed moments ago
  counts. The adapter reads the cluster once and keeps the result. Where the cluster cannot be read at all, the
  declared names are unknown rather than missing, and the check stays silent. A missing SUBSCRIPTION is
  deliberately not an error: the cluster buffers a published message for its time-to-live, so a workflow reaching
  its catch event later still gets it. `sendSignal` carries no such check on this adapter.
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
  `secondaryBpmnProcesses` of the same workflow aggregate, a task in it learns the iterations its call activity
  sits in. `@MultiInstanceElement` and its siblings name the BPMN id of the element in the CALLING process. Where
  your model says nothing about it, the adapter writes `propagateAllParentVariables="true"` at such a call
  activity. That is what the model already meant. A call activity of yours saying `false` is left alone, and the task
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

Behind the scenes, the cluster refuses every command against a task in state `CREATING` with HTTP `409`. That
looks like a task which no longer exists. The adapter reads it correctly, as a task the cluster holds. Your
transaction commits, and the completion is sent once the task has been created, a round trip or two later. Where
it takes longer than that, the completion waits in the outbox and arrives with its next attempt, so a slow
cluster costs you time and never the completion.

The same holds for a task in state `UPDATING`, held there by an `updating` listener you modelled yourself. It is a
task the cluster has, and the adapter treats it as one.

## Decision tables

Put the `.dmn` files of your workflow module next to its BPMN files, below
`<workflow-module-id>/processes/<adapter-id>`, and the boot deploys them with the processes: one `DeployResourceCommand`, one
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

The cluster evaluates it, so no `@WorkflowTask` method is expected for that task. A business rule task which
carries a `zeebe:taskDefinition` instead is an ordinary VanillaBP task and is wired like a service task.

What comes back is a variable of the workflow, and reading it in Java needs no DMN (Decision Model and Notation)
knowledge: an input mapping on the following task and a `@TaskParam` parameter.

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

The start also checks the id of every decision you deploy. Two workflow modules of yours bringing a decision of the
same id get a WARN naming both of them. A decision id the cluster already held is reported as well, see
[a name the cluster already held](#a-name-the-cluster-already-held).

## What reaches the cluster

A FEEL expression can only see what VanillaBP pushed as a process variable. So by default this adapter
**shares everything** unless you exclude it with `@NoSyncWithBPMS` (see
[workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)). [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#1-a-command-carries-the-shared-aggregate-values-and-the-aggregate-id-variable-nothing-else)

The shared attributes are pushed whenever the adapter talks to the cluster on behalf of a workflow: starting a
workflow (also by message), **completing a job at the end of a `@WorkflowTask` method** (a `TaskException` becoming
a BPMN error included), completing or canceling an asynchronous task, completing a user task and correlating a
message. The push at the end of a `@WorkflowTask` is why a gateway directly behind a service task works: the
gateway evaluates the values that method produced. The jobs of the user-task lifecycle listeners push nothing. They
only hold back a step of a user task which stays in the cluster, and the aggregate state reaches the cluster when
that user task is completed.

`ProcessService#aggregateChanged(aggregate)` pushes on its own, for the process instance or for the scope a task
runs in. A called instance gets a copy of its caller's variables when the call activity starts it. It gets nothing
which the caller learns later. So `aggregateChanged(aggregate)` also writes into every running called instance which
carries the aggregate's ID, and a gateway in a called process decides on the pushed values as well. It finds those
instances through the cluster's search, so a called instance the search does not show yet keeps the values of its
call. Camunda 8 addresses variables by keys only, so the adapter has to find the workflow first. That is one of the
reasons it needs a cluster it can search, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).

Independent of the annotations, the **workflow aggregate's ID is always written** as a process variable named after
the aggregate's ID attribute. VanillaBP finds the workflow again through that variable, on every release line and
whatever the business id below says. It is always written as a string. This matters when you search for instances
yourself: the cluster stores variables as JSON and compares against that JSON, so `{"name":"id","value":"\"4711\""}`
finds the instance and `"4711"` without the quotes finds nothing.

Nobody but your application picks that value. It is the id of the workflow aggregate, your code assigns it, and
the cluster only keeps it. So the value you search an instance by is the id your application knows the workflow
by. What VanillaBP makes of a name it finds in that variable is the platform's rule and is written down there:
[Starting workflows](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows#how-vanillabp-tells-the-two-apart).

What the cluster makes of each of those values, such as the decimal place it drops and the whole number it
refuses, is described in [What becomes of a shared value](What-becomes-of-a-shared-value).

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
clicks further away, so tracing a workflow back to its aggregate gets shorter. Nothing else changes. VanillaBP
keeps finding a workflow by the variable and never reads this field back. Searching by business id reads the same
index as every other search, so it is no shortcut either.

It is off by default, because the field is yours until this adapter takes it. A business id can be assigned only
once and never changed, so an installation which wants its own value there would lose it without being asked. Three more
things follow from that:

- the id is written when the workflow is CREATED and never assigned afterwards, so a workflow somebody else
  started keeps whatever business id it has;
- an aggregate id longer than the cluster's limit of 256 characters is **cut** to that length rather than
  refused. Nothing reads it back, and refusing at the start of a workflow would be the worst place for a refusal.
  The boot says so once, and nothing is written per started workflow;
- on the 8.8 line the field does not exist, and a create carrying one is answered with `400`. So the key is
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
those types still works: VanillaBP converts the `Double` the cluster returned into it. You see the difference with
`@TaskParam Object`, which hands your method the class the cluster returned: the same model on Camunda 7 gives
you a `BigDecimal` where this one gives you a `Double`.

The scale of a decimal is gone. An aggregate sharing `120.50` reads back as `120.5`, on every route and
whatever `ObjectMapper` you configure. The broker keeps its variables as MessagePack, and MessagePack has no
decimal type, so the scale is dropped before this adapter ever sees the value. Where the number of decimal places
carries meaning of its own, share the value as a `String`, and read
[What becomes of a shared value](What-becomes-of-a-shared-value) for what else the way out changes.

A task without a `zeebe:ioMapping` still gets the value. Zeebe resolves a job's variables up the scope
hierarchy, so a `@TaskParam` finds a process variable wherever its task sits, on a branch of a parallel gateway or
inside a subprocess. The same model on Camunda 7 hands your method `null` as soon as the task does not sit
directly in the process, because that engine reads the task's own scope. Keep this in mind when you port a model
between the two, because no message of either adapter mentions it.

A value your type cannot hold fails the job before it becomes an incident. VanillaBP refuses a conversion
which would change the number, instead of silently cutting it down. So your method is never called and the
delivery fails. Where the element writes `retries`, the cluster hands the job out again; its retries do not know
that the next attempt will read the same value. Only the last one raises the incident. Without `retries`, the
first one does, see [a task is retried only where the model asks for it](#a-task-is-retried-only-where-the-model-asks-for-it). The message is in the job's `errorMessage`, in the incident of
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
| `=string(total)`, the text of the decimal | `int` | refused the same way, because the text of a number is a number |

The nine rows run in every build of this adapter against a cluster. The two paragraphs about `@TaskParam Object`
and about the missing input mapping come from that measurement and from nothing else, so read them as what a
cluster of this line did, not as a promise it will keep.

## Keeping workflow modules apart

On startup the BPMN resources of each workflow module are deployed in a single deploy command per module. Which
scope they land in is decided by the
[name-clash-avoidance mode](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided) [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#2-workflow-modules-are-kept-apart-by-scoping-the-identifiers):

| Mode | Deployment | Job workers |
|---|---|---|
| `by-adapter` (default) | into a **tenant named after the workflow module**, the version-1 behavior. `vanillabp.adapters.<adapter-id>.tenant-id` overrides the name (one tenant for several modules) | subscribe for that tenant |
| `use-prefix` | into the **default tenant**, with prefixed identifiers instead: process ids, message names, error codes, signal/escalation names, **job types and the user-task form reference** (the latter two additionally scoped by their BPMN process) | subscribe for the prefixed job types |
| `none` | into the default tenant, nothing prefixed, so your identifiers have to be unique across modules | subscribe for the plain job types |

With prefixing you can do without tenants. That matters because Camunda licenses per tenant. It is transparent:
your BPMN, your business code and your configuration keep the plain identifiers, and the adapter translates at every
boundary (starting a workflow, correlating a message, throwing a BPMN error, delivering a job, the viewer API). Where
you wrote a name as a FEEL expression instead, the prefix goes INSIDE the expression, see
[a name written as an expression](#a-name-written-as-an-expression).

**A cluster without multi-tenancy rejects tenant ids.** The default `by-adapter` is version 1's behavior, so an
application upgrading without touching its configuration keeps addressing the workflows it started before. In
return it needs something from the cluster: a tenant id other than `<default>` needs multi-tenancy enabled AND the
tenant present. A cluster started from the stock image has multi-tenancy switched off. The adapter looks the tenant
up before deploying. In both cases the boot fails with a message naming the properties to change, instead of the
engine's raw rejection:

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

The warning is then gone (a DEBUG line remains). This is a statement you make, not a log-level setting. If the
statement is wrong, two workflow modules address the very same processes and jobs, and nothing tells you any more.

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
classes claims. In a process they claim it does not deploy, and your boot says so, see
[the BPMN model for Camunda 8](#the-bpmn-model-for-camunda-8).
The external form reference of a user task is treated the same way: in a process your classes claim, an
expression there does not deploy either.

The rule does not ask whether Camunda 8 evaluates an expression at that place today. A list of such places would
go out of date with every Camunda release, while the rule cannot be wrong: where no expression is evaluated, a value of
yours starting with `=` does not appear, and where Camunda learns to evaluate one, nothing changes for you.

**One model does not boot: an expression which composes the prefix itself**, at any of those places. It would be
given a second one, the cluster would be asked for `loan-approval__loan-approval__PaymentHandling`, and whatever
reads that name would fail the moment a workflow reached the element. The boot ends instead and names the file, the
element, the attribute and the expression to take the prefix out of.

Know what the rewrite costs you before you read a message about it. Camunda 8 parses the FEEL of a model while it
deploys it, so a syntax error in your own part makes the deployment fail. The cluster's answer then quotes the whole
framed expression and counts its column from the opening quote, not from your text:

```
- ERROR: failed to parse expression '"loan-approval__" + string(whichProcess +)': Expected (binaryComparison |
  between | instanceOf | in | "and" | "or" | end-of-input):1:27, found "(whichProc"
```

Without the frame the same error reads `:1:14`. So when the deployment of a prefixed workflow module is refused,
the message explains what such a quote includes and names the elements it can be about. The same frame shows up where
your expression yields `null`, together with the name of the variable it could not read:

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

It holds because the iterations are known from the CALLER's model, and that model is complete when your
application starts. So the adapter writes them down. While deploying, such a call activity gets one more input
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
ITEM and not the depth, so let your `inputCollection` hold identifiers rather than objects. It should hold
identifiers anyway, because the collection itself travels to the cluster.

### Two workflow modules with the same BPMN process id

Two of your workflow modules may use the same BPMN process id as long as the cluster keeps the two modules apart.
Where nothing does, the cluster holds one definition under that id and loses the other. So one of the two modules
runs on a model nobody deployed, and the cluster decides which one. The boot therefore ends while the SECOND of the
two modules deploys:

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
| `none` | nothing is scoped, so the boot ends. This is the mode a cluster without multi-tenancy leaves you with |

Here the adapter tells the core the tenant each of the two modules would really be deployed to, and the two tenants
are compared. No tenant at all is a scope like any other: two modules in the `<default>` tenant are in the
SAME scope, while one of them against a module with a tenant is separated. On a cluster without multi-tenancy the
`<default>` tenant is all there is, so nothing separates anybody there, which is the truth about that cluster.

The message offers a tenant per workflow module as a way out. On Camunda 8 `tenant-id` is an adapter-wide key, so
you cannot give one module a tenant of its own. Instead, either drop the adapter-wide name, which gives every
module a tenant named after it, or rename the BPMN process in one of the two modules, or switch to `use-prefix`.

### A name the cluster already held

The modes above keep YOUR workflow modules apart. They say nothing about a name which was in the cluster before
your deployment arrived. Such a name is just as real: another application's process id, or a decision somebody
deployed years ago. Both deployments succeed, and the cluster decides on its own which definition a start reaches.
So the adapter asks the cluster while each workflow module deploys, and one WARN per module lists what came back.

```
Adapter 'camunda8' asked its BPMS which identifiers of workflow module 'loan-approval' it already holds, and got 1
of them back. Both sides deploy the same name, so the BPMS alone decides which of them a start or a message
reaches. ...
  - BPMN process id 'LoanApproval', which the BPMS sees unchanged (mode 'none', vanillabp.adapters.camunda8.name-clash-avoidance),
    is already held by a process definition the cluster deployed from 'another-application.bpmn' (version 4,
    definition key 2251799813685249). VanillaBP cannot tell this from an earlier deployment of this application, so
    this line may be harmless
```

The adapter can ask about a BPMN process id and a DMN decision id, because the cluster keeps a searchable record
of both. A message name, a signal name, an error code, an escalation code and a job type have no such record, so
nothing is said about them and the silence means "not asked" rather than "nothing found".

The last sentence of the line matters most. A cluster records no owner of a definition, so the adapter compares the
resource your deployment was recorded under. A definition from one of your own files is yours, with every version
of it, and stays out of the report. This cannot tell apart a file of yours which you have since RENAMED and a file
of somebody else which happens to carry a name you use too. You look the definition up by the version and the
definition key in the line. If you delete a definition of your own which you do not want to hear about again, the
line is gone for good.

A finding under the mode `none` is the one to read twice. Nothing is prefixed and no tenant separates anybody, so a
second application on the same cluster really does share the name. The ways out are the two modes above or a name
nobody else uses.

**What a shared job type costs when a job reaches the wrong application.** A worker subscribes to a job type
cluster-wide, so where two applications share one, the cluster hands each job to whichever of them asks first. The
application which gets it reads the workflow aggregate id out of the job and looks it up in its own database. It
finds nothing, and the delivery is refused.

The refusal is loud on purpose. The job is failed. A user-task listener job is failed with no retries left, so the
cluster raises an incident at the first delivery, and the user task stays in `CREATING` or `CANCELING` until an
operator resolves it. VanillaBP could quietly hand the job back, and the delivery would cost the owning application
nothing. It does not, because then nobody would ever learn that two applications share this cluster and take each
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
the task definition. Nothing is written into the delivery store for it. That record would sit in the application
which wrongly got the job, while whoever investigates reads the records of the application which owns the
workflow.

A job of a workflow NOBODY owns ends the same way, and there the incident is the whole answer. That is what a
process instance left behind by an earlier run of your tests produces: its `canceling` listener job is offered to
the next worker of that job type, no database anywhere holds the aggregate, and the instance has to be removed
from the cluster.

So a shared job type is not a slow path. It is an outage of one task per delivery. Keep the applications apart by
their scope, which is what the two modes above are for.

Two lines of the same shape are about your own application rather than about somebody else's. Where two of your
workflow modules declare the same message name, signal name, error code, escalation code, job type or decision id,
both sides are named, because under `none` and under one adapter-wide `tenant-id` the cluster sees one name where
you mean two. Of those, a job type is the expensive one to get wrong: a worker subscribes to it cluster-wide, so
the worker of one module fetches the jobs of the other. It is also the one name in that list which the Camunda 7
adapter says nothing about. There a task definition is resolved inside its process, and nothing subscribes to it
engine-wide. A decision id is checked the same way on both, so a workflow module you move from one of them to the
other keeps the check. The adapter says the same where a version the cluster STILL HOLDS carries such a name. That
is how a workflow module you deployed years ago can still reach into what you deploy today. The names of what you
deploy now are read off the files being deployed. Only the models of the versions the cluster still holds are read
from the cluster.

None of this can fail a boot, and none of it has a property. It costs one search per workflow module plus one per
decision table. A cluster which cannot be searched is refused before any of it runs, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).

### Two adapter ids on one cluster

Migrating a workflow module from tenants to prefixes means running both scopes side by side for a while: two
adapter ids of type `camunda8`, one cluster, differing only in `name-clash-avoidance`, the new one first in
`vanillabp.prioritized-adapters`. New workflows start in the new scope, and the ones which are still running have to
keep being served by the old one. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#3-a-cluster-key-never-says-which-scope-it-belongs-to)

The two are told apart by the scope a workflow was deployed under: the tenant, or the prefixed process id. The key
of a task does not tell them apart. Job keys, user-task keys and process-instance keys are unique per CLUSTER, so
the adapter of the new scope can address a task of the old one. And the cluster does not stop a credential which
may use both tenants either (a migration has one). So VanillaBP compares the scope before an adapter claims a
workflow or a task. This keeps a message for an old workflow from being published under the new name, where nobody
waits for it.

One consequence for such a setup: **it costs one search per election of a task**, and only where a second id
shares the cluster. An application with one Camunda 8 adapter pays nothing for it. Finding the scope of a task key
is a search like any other. A cluster which offers no search is refused while the adapter deploys anyway, whether
one adapter id addresses it or two, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).

Where each adapter id has a cluster of its own, none of this applies: keys cannot be confused across clusters.

## How many handlers run at once

Every worker of one adapter id shares a fixed number of execution slots, and a `@WorkflowTask` method holds one of
them for as long as it runs. That covers all four kinds of worker this adapter opens: one per task definition, one
per user-task lifecycle listener, one per start event the cluster fires itself, and one per process whose end is
reported. It covers every workflow module the adapter serves as well, so blocking inside a handler is never a
local decision.

The default is four slots on four platform threads. The Camunda client's own default is one. One is too few, and
not only for throughput. Nothing passed a number through, and on the 8.8 client that single thread also scheduled
the polls of every worker. So a handler which blocked stopped the adapter from asking the cluster for work at all,
and no client-side signal showed it. Measured against a real cluster, an unrelated job of another
worker waited 8 seconds behind a blocking handler with one thread, and 13 milliseconds with four.

The number counts handlers, not threads shared with anything else. Whichever mode you configure, the adapter hands
the client an executor of its own which schedules the polls on threads no handler can occupy. The 8.9 client keeps
the two apart by itself, the 8.8 client does not. Because the adapter does it, an application behaves the same on
every line and can move between them without re-reading this page.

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

When your handlers hold every slot, your application has no capacity left. A job fetched then would wait in front
of the slots and use up the lock it was handed out with. So a worker of this adapter polls while a slot is free and
waits when none is. Meanwhile the job stays at the cluster, where another instance of your application can take
it. It is late by no more than the time a slot needs to become free.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#18-the-adapter-supplies-the-executor-and-a-worker-asks-for-work-only-while-a-slot-is-free)

Asking is not the same as being answered, and that is the one gap. A worker's request sits at the gateway for
`request-timeout` and is answered the moment a job appears, so a request which was already parked when your last
slot filled still brings its batch. What the rule stops is asking again, and asking again is what turns one batch
into a queue.

The rule leaves two more things alone on purpose. A worker whose handler just finished tops itself up right away,
which is the one case where fetching more is exactly right. And the rule decides how often work is fetched, never
how much one fetch brings. That is `max-jobs-active`, and what it does and does not bound is under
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
Where the activation carries a lease, which is the 8.10 line with `job-lease: use`, there is no race left. The
cluster takes the answer only from whoever holds the newest token, so the second run wins. A late answer from the
first run is recognised as outdated and dropped, with a line saying the work was done twice. The GA (generally
available) lines have no token, so the run which answers first is kept. With a handler which never returns, that
is the second run as well. What the first run hears when it finally answers is a job which is gone. Both are
under [a job somebody else holds](#a-job-somebody-else-holds).

The health check stays green through all of it, because the cluster is fine and so is the connection to it. Only the
log and the gauges show it.

`vanillabp.camunda8.execution.oldest.seconds` is how long the oldest handler of this adapter id has been running.
It rises and never comes down while a handler is stuck. `vanillabp.camunda8.execution.overdue` counts the handlers
which ran longer than the `job-timeout` of their own task, so each of them has lost the lock of the job it works
on. `vanillabp.camunda8.execution.slots.in.use` sits at the configured number meanwhile, while
`vanillabp.camunda8.jobs.waiting` stays at zero. That pair means slots which nobody gives back. A busy application
looks different: there jobs wait in front of the slots.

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

One more problem used to hit the 8.10 line while it was built against an alpha. It was not this adapter's
doing. Up to `8.10.0-alpha5` the Camunda client planned its next poll only when no job of that worker
was still in a handler, so from the first poll which brought nothing back that worker stopped asking at all,
even with free slots. It hit the one worker, which here is one job type. Camunda fixed it in `8.8.37` and
`8.9.18`, and carried the fix into `8.10.0-rc1` and into the release `8.10.0`. Every line is built against a
client which has it. It was reported to Camunda as SUPPORT-34723. Measured against `camunda/camunda:8.10.0-rc1`
on 2026-09-25: with four slots and one handler blocked, the worker kept asking and was handed the same job again as
soon as its lock ran out, four times over. So on this line a handler which never returns costs more than its own
slot. It is handed the same job once per slot until it holds them all. And once it holds them all, the client can
no longer complete a request of your application either, because it answers its own requests on the executor those
slots belong to. Where you still run an older 8.10 pre-release, `stream-enabled: true` keeps the jobs coming,
because a streamed job is not counted there.

The time limit belongs in your handler. Give the remote call it makes one of its own, where the call and the cost
of giving up on it are both known.

### Virtual threads

`worker-threads: virtual` runs each handler on a virtual thread instead of on a pool of platform threads. Nothing
else about the mode differs: the timing runs on threads of its own either way, and so does the rule above.

Virtual threads have no limit, and the client's limit counts per worker, so the mode is bounded by
`worker-threads-bound`. Its default is the same four the platform mode would have used, which means switching the
mode changes how threads are made and not how much runs at once.

Before this mode was offered, it was measured whether a handler pins its carrier thread (blocks the platform
thread under the virtual thread). The measurement ran on Java 21 with `-Djdk.tracePinnedThreads=full` and the
`jdk.VirtualThreadPinned` JFR event: Spring's transaction manager and
Narayana on Quarkus, each against H2 and against PostgreSQL, produced no pinning at all. An older driver may still
hold a monitor across a blocking call, and JDK 24 removes the question for everyone. If your stack is exotic, take
the measurement yourself before switching.

## Timeouts and worker settings

All of these keys live at `vanillabp.adapters.<adapter-id>.*`. The scope column says where else a value may be set, where
the most specific one wins (see
[task-scoped adapter configuration](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#task-scoped-adapter-configuration)).

| Property | Scope | Default | What it decides |
|---|---|---|---|
| `worker-threads` | adapter | `4` | how many handlers of this adapter id run at once, as a number of platform threads or the literal `virtual`. Size it against the connection pool, see [above](#how-many-handlers-run-at-once) |
| `worker-threads-bound` | adapter | `4` | how many handlers run at once while `worker-threads` is `virtual`. It defaults to the number the platform mode would have used, so the mode is a decision about threads and not about load. Configuring it without `virtual` fails the boot, because it would be ignored |
| `max-jobs-active` | adapter | eight per slot, at most `32` | how many jobs ONE worker holds while its handlers work them off. It bounds that worker's queue and nothing beyond it: the client activates at most this many minus what it has not finished, and asks for more once that is down to thirty percent of it. The workers of one adapter id share the execution slots, so this number times the number of your workers is what could stand in front of them. That is why they only ask while a slot is free, see [above](#a-worker-asks-for-work-only-while-a-slot-is-free). At four slots the default is the client's familiar 32; at one slot it scales down to 8, so the last job of a batch waits for seven handler runtimes instead of thirty-one. Camunda's rule is `max-jobs-active < slots × (job-timeout / average handler runtime)`. A value below the slot count fails the boot: some slots could never be busy |
| `job-timeout` | adapter, module, workflow, task | `PT5M` | how long a delivered job stays locked for the worker. Longer than the worst-case runtime of the handler PLUS the queue in front of it, which is what `max-jobs-active` sizes |
| `async-task-lock-renewal` | adapter | `PT1H` | how long the lock of a job left open by a `@TaskId` handler is extended for, and with it how often that lock is renewed. It has to sit clearly below `vanillabp.delivery.retention` (seven days, and following `vanillabp.outbox.retention` where you do not set it), because the record of the delivery answers the redelivery which renews the lock. A value which is not below it fails the boot. What an hour costs is one activation, one read of the delivery record and one lock command per open task per window, which is 0.28 per second at 1,000 open tasks and 2.8 per second at 10,000, on the same execution slots your handlers run on |
| `async-task-max-age-action` | adapter | `report` | what this adapter does with a task VanillaBP reports as older than `vanillabp.delivery.max-task-age` allows. `report` leaves it at that message, `incident` stops renewing the lock and fails the job, so the cluster raises an incident naming the workflow aggregate and the age. See [a task nobody completes](#a-task-nobody-completes) |
| `retry-backoff` | adapter, module, workflow, task | `PT10S` | how long the cluster waits before it hands a FAILED job out again. It matters only where the element writes `retries`, see [a task is retried only where the model asks for it](#a-task-is-retried-only-where-the-model-asks-for-it). Without a backoff the redelivery is immediate, so a handler failing on something which needs a moment (a locked row, a service which is restarting) uses up its retries before the cause has passed, and the incident says nothing about what really happened. Ten seconds leaves a transient cause time to clear and still lets `retries="3"` be done within half a minute. Size it against how long the dependency your handlers call needs to come back, not against the length of the handler. A job failed with no retries left carries no backoff, because there is no next attempt to delay. Your MODEL may name it as well, see [a backoff the model brings](#a-backoff-the-model-brings). See [when the cluster says it is busy](#when-the-cluster-says-it-is-busy) |
| `shutdown-grace` | adapter | `PT20S` | how long a shutdown waits before the client is closed: for the handlers this adapter still has inside the application, and for its workers to be released by the cluster, which can take up to `request-timeout` and is what keeps the next start from waiting for a lock (see [after a restart](#what-a-restart-costs-the-application-which-starts-next)). Every shutdown pays part of that request window, even one with nothing in flight, so this key is the ceiling on the wait and `request-timeout` is its length. Choose it longer than an ordinary handler and below the shutdown budget of whatever runs the application, so VanillaBP is never the reason a container is killed: Spring Boot's `spring.lifecycle.timeout-per-shutdown-phase` and Kubernetes' `terminationGracePeriodSeconds` both default to 30 seconds, and raising the grace above them means raising those too. `PT0S` switches the waiting off. See [a restart while work is in flight](#a-restart-while-work-is-in-flight) |
| `health-timeout` | adapter | `PT2S` | how long the health endpoint waits for the cluster to answer its topology request. The check runs on the thread serving the health request, and whatever polls that endpoint has a timeout of its own: Kubernetes' readiness probe defaults to one second and gives up after three failures, so a check waiting longer than the probe turns a slow cluster into a failing probe without ever reporting DOWN. Two seconds is far above the round trip to a healthy cluster and below what a probe is willing to wait. The client's own `request-timeout` is deliberately not reused: ten seconds is right for a command carrying work and wrong for a question about liveness. `PT0S` switches the check off, and the adapter then reports UNKNOWN saying so. See [what an operator gets to see](#what-an-operator-gets-to-see) |
| `startup-wait` | adapter | `PT10M` | how long the start waits for a cluster which is not answering yet. The adapter asks with a topology request, the same question the health check asks, before its first round of requests to the cluster. The tenant check, the deployment, the question whether the cluster can be searched and the version queries all fail together while a cluster is still booting, so waiting once covers all four. Three things end the wait, whichever comes first: the cluster answers; the wait runs out, and the start ends naming the address, the time waited and the last answer; or the cluster answers something a repeated request cannot change (a rejected request, a refused tenant), and the start ends at once. Ten minutes is long because it is meant for a cluster booting together with the application. It costs a late abort but not a late diagnosis, because a line every few seconds carries the cluster's last answer from the first attempt on. `PT0S` switches the waiting off, and the start then fails on the first round it cannot make. See [a cluster which is not there yet](#a-cluster-which-is-not-there-yet) |
| `vanillabp.delivery.max-task-age` | global, workflow module, workflow, task | `P30D` | how long a task may wait for its asynchronous completion before VanillaBP reports it. Not a Camunda 8 key and written here in full for that reason: the age is the same question on every BPMS, see [an open task and how old it is](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#an-open-task-and-how-old-it-is) |
| `poll-interval` | adapter | `PT0.1S` | how long a worker waits before asking for work again. This is the client's own default and there is no reason to change it before you have measured one |
| `request-timeout` | adapter | `PT10S` | how long a request to the cluster may take, which for an activation request is the long-polling window. Shortening it makes things worse: measured against 8.8, a shorter window cost 5.5 times the activation requests for a worse tail, so this property exists for the case nobody has met yet. It is the deadline of every OTHER request as well, including the deployment of a workflow module and every search. So a value below a second lets a healthy cluster answer too late, and the boot says so. A value which is not positive ends the boot, because a request without time cannot do anything |
| `stream-enabled` | adapter | `false` | whether the cluster PUSHES jobs to the workers instead of only answering their polls. It lowers the delivery latency and adds no concurrency, and it makes the client wrap the execution slots in a second limit of `max-jobs-active` permits whose acquire waits for the job timeout, so with streaming on the effective limit is the smaller of the two |
| `stream-timeout` | adapter | the client's | how long a job stream stays open before the client re-opens it. Only relevant with `stream-enabled` |
| `vanillabp.workflow-modules.<module>.message-time-to-live` | workflow module, workflow, message | the client's `PT1H` | how long the cluster keeps a published message. Not a key below `adapters.<id>` and written here in full for that reason: it means the same on every BPMS, so it names no adapter, and its widest level is the workflow module. The number does two jobs which pull apart: it BUFFERS a message published before its subscription exists, which wants it large, and it is the window a message id DEDUPLICATES in, which wants it small. That is why it resolves down to the single message, so a catch event whose message may repeat every minute and one published long before its subscription can differ. The most specific level is `workflows.<bpmn-process-id>.messages.<message-name>.message-time-to-live`, a map of its own next to `tasks`: a message is not a task. `<bpmn-process-id>` is the id of the process whose model waits for the message, also where that is a called process and you correlate through the process service of its caller. The platform reads these levels for every adapter, the same way as for the Camunda 7 family. A value for the whole application, below `adapters.<id>` or at a task ends the boot, and so does zero or less in a workflow module this adapter serves. Zero in a module only the Camunda 7 family serves means "do not wait" there and is left alone. Unset means unset: the client's own default applies and VanillaBP sets nothing on the command. Shortening it does NOT buy a short deduplication window, because the cluster sweeps expired ids on its own interval, see [message deduplication](Deviations#message-deduplication-lasts-as-long-as-the-message-ttl). A workflow started BY message gets the same three levels, read for the process whose start event has the message. Its deduplication lasts as long as that time-to-live, so give a start message a long one where a double-started workflow would hurt |
| `max-message-size` | adapter | the client's | the largest message the client accepts, in bytes |
| `keep-alive` | adapter | the client's | the keep-alive interval of the client's connections |
| `max-http-connections` | adapter | the client's `100` | how many HTTP connections the REST transport may open. Every worker holds one of them while it waits for work, and this adapter opens one worker per process and kind, so an application with as many workers as the pool has connections leaves none for the requests which answer a job. What waits then arrives up to one `request-timeout` later, and nothing else in the log explains it. The start says so and names both numbers and this key. It raises nothing on its own: the size of the pool is your decision about your own resources. Measured on 2026-09-26 against `camunda/camunda:8.10.0-rc1`, 115 workers against the client's 100 connections took 10412 ms where the same 115 against 256 took 215 ms |
| `override-authority` | adapter | none | the authority a TLS certificate is verified against, for a gateway reached under another name than its certificate carries |
| `workflow-visibility-timeout` | adapter | `PT10S` | how long VanillaBP keeps looking for a workflow this cluster holds but does not report yet, see [below](#the-lag-of-the-query-api) |
| `ended-workflow-visibility-timeout` | adapter | `PT3S` | the same window for a workflow the ENGINE no longer holds, where all that is still on its way into the query API is the end of that workflow. The adapter asks the engine before it searches, so it knows which of the two cases it is in, see [below](#the-lag-of-the-query-api) |
| `job-lease` | adapter | none, and it has to be set | whether the jobs this adapter holds from the activation to the answer are activated with a lease. On a release line whose cluster has one, a missing value ends the boot: a lease cannot be taken back per job, so it is not something to default into. On 8.8 and 8.9 the key is accepted and ignored with one line in the log, so one configuration serves an application on either line. See [a job somebody else holds](#a-job-somebody-else-holds) |
| `allow-connectors` | adapter, module, workflow | `false` | whether an element built from an element template (`zeebe:modelerTemplate`) is left to the runtime which owns it, a Camunda connector in almost every case. With it on, such an element gets no wiring validation and no worker, see [the BPMN model](#the-bpmn-model-for-camunda-8). It resolves at three levels rather than four: the task level is keyed by the task DEFINITION, and a connector's task definition is the connector's own type, which every element using that connector shares, so it could not address one element. The model decides that instead. VanillaBP 1 had this key at the root of `vanillabp.*`, where a more specific level could only turn it ON; here the most specific configured value wins in both directions, so a workflow module may switch OFF what the adapter switched on. Every boot of a module which allows connectors writes a warning naming the elements and what they cost, and no key silences it |
| `allow-listeners` | adapter, module, workflow | `false` | whether a listener you modelled (a `zeebe:taskListener` of a `zeebe:userTask` or a `zeebe:executionListener` of any element) is served by a `@WorkflowTask` method. Off means a model carrying one does not boot, and the message says what to do; on means one method per listener, and the job type of the listener is its task definition. It resolves at three levels rather than four for a reason of its own: the task level is keyed by the task DEFINITION, and whether a listener becomes a task at all is what this key decides, so there is no task definition to key a level by yet. VanillaBP 1 served the task listener of a user task and said nothing about it. Every boot of a module whose listeners are served writes a warning naming them and what they cost, and no key silences it, see [the BPMN model](#the-bpmn-model-for-camunda-8) |

Choose `job-timeout` **longer than the handler's worst-case runtime**. A too-short timeout hands the job to a
second worker while the first one is still working, and two deliveries running at the same time both reach the
handler. What VanillaBP remembers about a delivery covers only work which is already committed (see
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

### A task is retried only where the model asks for it

When the method of a service task throws, VanillaBP rolls its transaction back and reports the job as failed. Whether
the cluster hands the job out again is decided by your model. Write the attribute `retries` on the
`zeebe:taskDefinition` of the element, and the job keeps one retry less with every failure, as Camunda does on its
own:

```xml
<bpmn:serviceTask id="assessRisk">
  <bpmn:extensionElements>
    <zeebe:taskDefinition type="assessRisk" retries="3" />
  </bpmn:extensionElements>
</bpmn:serviceTask>
```

Without the attribute, the job is failed with no retries left, so the cluster raises an incident at the first
failure. Camunda alone would give such a job three attempts. VanillaBP does not, because a task should run a second
time only where somebody said that this is safe. Version 1 did the same from 1.7.1 on.

Remember the tasks which run at the same time and write one workflow aggregate with a version attribute. When two
of them commit at once, one of them fails with an optimistic locking error and needs a second attempt. So they need
`retries` as well.

The adapter reads the model of the process version the job belongs to. So a workflow which still runs on an older
version is judged by that version's model, and changing the model only changes new workflows. If that model cannot
be read for a moment, the job keeps one retry less, and one warning per element says so.

A listener you modelled and allowed with `allow-listeners` follows the same rule. It asks for retries by writing
`retries` on the listener itself. The `zeebe:taskDefinition` of the element speaks only for the task:

```xml
<zeebe:executionListeners>
  <zeebe:executionListener eventType="end" type="archiveTheOrder" retries="3" />
</zeebe:executionListeners>
```

Without the attribute, a failed listener job raises the incident at once, and one line per listener says why. A
method which serves a listener may write as well, so it runs a second time only where you said this is safe.

The listeners VanillaBP writes into your model follow the same rule. One sits on each start event and builds the
workflow aggregate of a workflow somebody started without VanillaBP. One sits on the process and calls your
`@WorkflowEnded` method, and from line 8.10 on a second one does that for a canceled workflow. Nobody can write
`retries` on them, so a failure raises the incident at once. Your `@WorkflowStartedByBpms` and `@WorkflowEnded`
methods run once per delivery and are not tried again on their own. To try again, give the job a retry in Operate
and resolve the incident. VanillaBP still writes `retries="1"` on these listeners. That retry is only used when a
delivery gets lost on the way, see
[a delivery can be late](Deviations#a-delivery-can-be-late-when-its-activation-is-lost-on-the-way).

The backoff below matters only where the element writes `retries`. Without it, there is no next attempt to wait for.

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
application never deployed. That is exactly the situation of an application coming from version 1.

**Which of the two wins.** The more specific statement does, and the header is a statement about one single
task: it beats `retry-backoff` at the workflow, the workflow-module and the adapter level. Against the task
level of `retry-backoff` it loses. Both speak about one task, and then the one you can change without
deploying wins. Where both are set and differ, one INFO line per element says which value the cluster
gets and where it came from.

That is also the choice between the two ways. The header travels with the model and stands where the modeller
sees the task. Changing it means deploying the model, and on Camunda 8 a changed model is a **new process
version**, which running instances do not move to. The property costs a restart and no new version. So: to
adjust the value in operation, configure it. To keep it with the process, model it.

A header which is not an ISO-8601 duration is a typo, and it is treated as one. The adapter warns once per
element, naming the workflow module, the BPMN process, the element and the value, and the configured value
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

Everything nobody reads is left out: what only the aggregate sync wrote into the instance, and what your model
declares for its own purposes. If your aggregate has a few large attributes, that is the whole of what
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

No key asks for more. A `@TaskParam` does not need one: the name it spells out is part of the derived list. That
leaves a variable which a handler reads under a name no annotation carries, a name built while the delivery runs. Such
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

- a **user-task listener** job gates the transition of a user task. Until it is completed, the task is not created
  (or not cancelled), and after the lock expires your `@TaskEvent` handler is called a second time for the
  same task.
- a **start-event listener** job gates everything behind the start event. Your `@WorkflowStartedByBpms` method
  builds the workflow aggregate when the job is delivered, and the id it gave that aggregate is written into the
  instance once the job is completed. A job whose lock expired before that calls your method a second time, and
  the id your method chooses decides what happens then. The same id finds the aggregate which is already there,
  and nothing is saved twice. A fresh id builds a second workflow aggregate. Derive the id from a value the start
  brings with it where a second one would be wrong.
- a **workflow-end listener** job is what lets the finished instance disappear. After the lock expires the
  `@WorkflowEnded` method is called again for the same workflow.

### The lag of the query API

`workflow-visibility-timeout` covers the lag of the query API. Finding a workflow means searching that API, and an
exporter feeds it asynchronously, so a workflow started moments ago is not searchable yet. Where VanillaBP knows
this cluster holds the workflow (it dispatched the start itself, or this cluster delivered a job of that workflow),
it keeps asking for this long instead of reporting the workflow as unknown. That is what makes "start a workflow,
then correlate the message which lets it continue" work in one go. Raise it for a slow exporter. A workflow nobody
started still fails immediately, so raising it only costs waiting time, and only in the case it was raised for.

`ended-workflow-visibility-timeout` covers the other half of the same lag, and it is much shorter. Before the
adapter searches, it asks the ENGINE whether it still holds the workflow, which the engine answers from the
partition in a millisecond or two. A workflow the engine no longer holds has ended. It has been in the query API
for as long as it ran, so only its END is still on its way there. Measured in September 2026, that took
176 to 445 ms on 8.10.0-alpha5, 255 ms on 8.9.19 and 2068 ms on 8.8.37. Three seconds covers the slowest of them,
and it is one number for every line because a cluster may be newer than the line you build against. It is not
zero, because a workflow which starts and ends within milliseconds is gone from the engine before the query API
has heard of it at all, and reporting such a workflow as unknown would send the next operation of a migration to
the other BPMS.

The same window applies where a push of a changed aggregate has to find the scope a task runs in: that scope, too,
is read from the query API. If it stays unknown, the adapter warns and skips the push instead of writing at the
workflow's own scope, which every branch of the workflow reads. A value meant for one iteration of a
multi-instance subprocess would silently overwrite what the siblings see.

### An asynchronous task, and the identity of a delivery

A task left open by a `@TaskId` handler keeps its job, and the adapter extends that job's lock by
`async-task-lock-renewal`. When the window passes the cluster hands the very same job out again, VanillaBP answers
that delivery with the outcome it recorded when the handler ran, and the adapter extends the lock by another window.
So the cluster's own redelivery drives the renewal, not a timer of VanillaBP's. Your handler never sees any of it,
and the job survives for as long as the workflow needs it. A redelivery does not call the handler again: the
cluster identifies a job by its KEY, which stays the same across every redelivery.

The window is one hour by default. That number follows from another one and is not a matter of taste. The record
answering the redelivery is kept for `vanillabp.delivery.retention`, seven days by default, so the window has to
stay well below it. An hour is a factor of 168 below, which leaves room for a retention somebody lowered without
thinking about this. A lower value costs more than it seems: every renewal is an activation, a read of the delivery
record and a lock command, and it runs on the same execution slots your handlers use. A window which is not below the
retention ends the boot with a message naming both properties and both values.

The key used to be called `async-task-timeout`, and it meant something else: a job's lock was extended once, to a
horizon of fourteen days. That horizon outlived the records which keep a redelivery from running the handler again.
So every asynchronous task open for longer was processed twice, and nobody was told. Configuring the old key
now ends the boot with a message naming the new one.

### A task nobody completes

Nothing in the renewal asks whether the task is still expected, and there is deliberately no callback for it. An
application which knows its task is obsolete has `ProcessService#cancelTask`. One which lost track of the task
could not answer such a question truthfully anyway. What VanillaBP does instead is measure. The delivery record
carries the moment the handler ran, so the distance to now is the age of the open task, and
`vanillabp.delivery.max-task-age` says how long that may be. It is thirty days by default and it reports rather than
acts, because a task waiting for a person or for a partner may legitimately run for weeks. The report is one WARNING
per task naming the workflow module, the process, the workflow aggregate and the age, not one per renewal.

On Camunda 8 there is a better place for it than a log, and `async-task-max-age-action: incident` puts it
there. The adapter then stops renewing the lock of an overdue task and fails its job with no retries left, so the
cluster raises an incident carrying the same facts. Operate shows it next to every other incident, and resolving it
means completing or cancelling the task and retrying the job there. Camunda 7 and the Process-Engine-API have no lock
to renew and therefore nothing to add beyond the report.

**A job key is unique inside ONE cluster, and that has one consequence worth knowing.** VanillaBP remembers a
processed delivery under the adapter id together with the job key the cluster gave it, so two adapter ids never share
an identity. A migration between two clusters uses exactly two differently configured `camunda8` adapter ids, so it
is safe even though both clusters hand out the same job keys. What is NOT safe is keeping one adapter id while
REPLACING its cluster. A rebuilt cluster (a restore, a freshly created environment) starts its keys over. A record
of the old cluster can then answer a delivery of the new one, and that task is silently skipped.

When you replace a cluster, delete the records of that adapter id. Both stores keep it in a field of its own, which
is what the statement matches:

```sql
DELETE FROM VANILLABP_TASK_DELIVERY WHERE ADAPTER_ID = 'my-c8'
```

```js
db['vanillabp-task-deliveries'].deleteMany({ adapterId: 'my-c8' })
```

Do not match the key instead. It has the form `<adapter-id>|<workflow-module-id>|<bpmn-process-id>|<event>|<delivery-id>` only
while it stays within 512 characters. A longer key is stored as `sha256:` followed by the digest of the whole key.
So a row beginning with `sha256:` is a key which did not fit, not a damaged record. A `LIKE 'my-c8|%'` therefore
misses exactly the records of the longest identifiers, and those are not a random sample of the table.

One case the column does not cover: a record written before `ADAPTER_ID` existed has none, and those rows answer to
`ADAPTER_ID IS NULL` (SQL) or `{ adapterId: null }` (MongoDB). Nothing can tell any more which adapter they belong
to. Where this adapter is the only one writing to the table, empty it and be done. Where several write to it, the
key prefix is all you have for those rows, with the gap described above. The records are hints about work which is
already committed, so losing them costs nothing but the deduplication window.

A job whose handler failed is reported to the cluster as failed. A failed commit counts too, for instance because
another branch of the workflow changed the workflow aggregate in between
([two writers on one aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#two-writers-on-one-aggregate)).
Where the element writes `retries`, the cluster counts the job's remaining retries down and redelivers it, and
raises an incident once they are used up. Without it, the incident comes at once, see
[A task is retried only where the model asks for it](#a-task-is-retried-only-where-the-model-asks-for-it). Operate shows it, and resolving it means fixing the cause and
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

You want it where a user task of yours can disappear without going through VanillaBP: a task list completing it, an
operator, a second application on the same cluster. You do not want it for the everyday case, because VanillaBP writes a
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
job command on the same key was accepted and the engine said it still holds the instance. So you can read a `404`
as "the task is over" only when you know the kind of key. You have to know it before you ask; the answer does not
tell you. It works the other way round too: hand a user-task key to a job command and you get `NOT_FOUND` for as
long as the task is open. VanillaBP is caught by neither, because it reads the kind of task off the model and
sends only the command which fits. Your own task list, or a script which rebuilds this question, can be.

What the question costs is one round trip per open user task of a workflow which is still running, and one side
effect. The command is an update which changes nothing, and the cluster fires a modelled `updating` task listener
on it anyway. Where your application serves that listener, VanillaBP recognises the job it caused and closes it
without calling your method, so you pay one job and nothing else.
Where the listener belongs to somebody else (a connector, a worker you do not run), VanillaBP sends no probe for
that element at all. To such a worker the probe is a real update, and a job nobody answers leaves the task in
state `UPDATING` for fifteen seconds while assigning and completing it are refused.
A model gets there in one way only: the element carries a `zeebe:modelerTemplate`, which is how your model says
that another runtime answers the job. There is no other way, because a listener no method of yours serves ends the
boot of a process one of your `@WorkflowService` classes claims, and a process none of them claims gets no task
delivered at all.

One thing to know if you run with very few execution slots. The update does not return until the listener job it
fired has been answered, and where your application serves that listener the answer comes from one of your own
[slots](#how-many-handlers-run-at-once). The probe holds the slot it runs on while a second slot serves the job,
so an application with `worker-threads: 1` and a served `updating` listener waits out the cluster's fifteen
seconds and learns nothing. No task is harmed by that; the wake-up is just slow.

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

One 409 is different. The cluster gives it as well for a task it is already ending: a task in `CANCELING`, because
its workflow is being canceled, or in `COMPLETING`, because somebody else completes it. Such a task cannot be
completed any more. So after a 409, `completeUserTask` asks the search for the state of the task. In these two
states it throws `TaskNotFoundException` before your transaction commits, so your changes roll back, as in version
1.10.0. The search runs a little behind the cluster, so a task which started to end a moment ago can still slip
through.

The workflow itself is asked about first, once, whatever this key says. That question is a command the engine
refuses. It costs one to two milliseconds, and where the engine no longer holds the instance, the answer covers
every task of that workflow at once.

### A job somebody else holds

`job-lease` decides whether the jobs this adapter holds from the activation to the answer are activated with a
lease. From the 8.10 line on a leased job carries a token, and the cluster takes the completion, the failure and
the BPMN error of that job only from whoever holds the current one. Every new activation of the job hands out a
fresh token and makes the one before it stale.

The case it is for is a lock which expires while your handler is still running. The cluster hands the job out
again, your method runs a second time, and both runs try to answer. Without a lease the first answer wins, so it
depends on which run finishes first. The age of the activation decides nothing. The run which
loses gets its command rejected with `NOT_FOUND` and logs a warning, and that warning reads exactly like a job
which is long gone. Measured against `camunda/camunda:8.9.19` on 2026-09-21 with one pod and one worker: both
orders were run, and both times the run which answered first was the one the cluster kept. With a lease the answer
of the older activation is refused whenever it arrives, and the workflow continues with what the newer run wrote.
The work is done twice either way, and `job-timeout` is there to prevent that. A lease only makes sure the better
of the two outcomes is kept.

```yaml
vanillabp:
  adapters:
    myengine:
      type: camunda8
      job-lease: do-not-use   # or: use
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
has to lease with the adapter. Two components which serve one job type and disagree about the lease run into the
starvation described above, and the extension's workers are the ones which would starve. Leave the key at `do-not-use`
while an extension of yours has not followed.

A lease also costs something when the cluster loses an activation. Now and then the cluster activates a job for
a request which has just ended, usually because a long poll timed out in the same moment the job became free.
Without a lease the gateway gives such a job back at once. With a lease it cannot: its FAIL command carries no
token, and the cluster refuses it. The job then waits until the lock of the lost activation runs out, which is
the `job-timeout` of that worker. Nothing is lost, but the delivery is late by one `job-timeout`. This is a defect
of the cluster, not of VanillaBP.

It is not rare. Measured against `camunda/camunda:8.10.5` on 2026-10-28: a worker which failed each job once with
a retry backoff of ten seconds, under the client's long poll of ten seconds, got 19 of 300 retries one or two locks
late. Without a lease, none of 300 were late. A longer HTTP timeout on the client does not help, because the race
is inside the gateway. A long poll of another length only moves the problem to handlers of another duration. So
until Camunda fixes its gateway, `do-not-use` is the safer value. You can switch to `use` later at no cost. Only
the way back from `use` leaves jobs behind.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#88-until-camunda-fixes-its-gateway-the-adapter-advises-against-a-lease-and-its-own-tests-keep-one)

### A restart while work is in flight

Deploying a new version means stopping an application which is working. Camunda 8 leaves what happens to that work
to the client, and the client does very little: closing a worker returns without waiting for the jobs it already
handed to a handler, and closing the client interrupts every running handler a few milliseconds later. An
interrupted handler throws, and an adapter which answers every failure by failing the job would spend one of that
job's retries on each restart. A job whose model writes no `retries` would even end in an incident at once. A rolling restart across replicas could walk a job into an incident which has
nothing to do with your business logic. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#6-a-restart-waits-for-the-cluster-to-let-go-of-the-workers)

So the adapter drains before it closes. When a workflow module stops, its workers are closed first, which ends the
delivery of new jobs, and then the shutdown waits `shutdown-grace` for the handlers which are still inside your
code. A handler which returns in that window commits and completes its job as if nothing had happened. Usually a
shutdown costs a few hundred milliseconds, and nothing is left behind. A module with nothing in
flight is not waited for at all.

What is still running when the grace period passes is named in the log, one line per job, carrying the job key and
the task. Those handlers are then interrupted by the closing client, and this is where the second half of the rule
applies: **while the module is shutting down, a failing delivery is not reported to the cluster as a job failure.**
The rule looks at the adapter's state, never at the kind of exception, because a handler interrupted by the shutdown
throws like any other one. Such a job simply keeps its lock. The cluster hands it out again once the lock expires,
with its retries untouched, and VanillaBP answers that redelivery from its delivery record: work which was already
committed is not repeated, and work which was not reaches your handler once more. Each of those jobs is logged at
INFO with its key, because a job left behind by a restart is a normal event and should still be a visible one.

All four kinds of worker follow this rule. A service task, a user-task lifecycle listener, a start event the cluster fires
itself and the end of a workflow are treated the same way, which matters most for the listener: it fails with no
retries left, so before this rule a restart during a notification produced an incident for something nobody did
wrong.

The grace period cannot protect a handler from a process which is killed rather than asked to stop. After a
`SIGKILL` or a `terminationGracePeriodSeconds` which ran out, the jobs in flight stay locked and come back when
their lock expires. That is the same outcome as a cut-off handler, only without the waiting. Size the grace so it
fits under the runtime's own budget and the case stays rare.

### What a restart costs the application which starts next

A worker asks the cluster for work with a long poll, and that request waits at the cluster until work turns up or
`request-timeout` (ten seconds) passes. Closing the worker does not cancel it, and neither does closing the client:
the request stays where it is. A job created while it is still there is handed to it, counts as activated, and
nobody answers it. So the worker of the application which runs by then sees that job only after `job-timeout` has
expired. Measured against `camunda/camunda:8.9.16` with the plain Camunda client, one application closed and the
next one starting seven seconds later, the first job took the full lock in all twenty runs (20027 to 21559 ms at a
lock of `PT20S`). With twelve seconds between them, which is beyond the request window, it took twenty
milliseconds.

This is the REST transport, which is what `prefer-rest-over-grpc` defaults to. Over gRPC the same scenario delivers
in milliseconds, because closing the client cancels the request: the cluster's gauge
`zeebe_long_polling_queued_current{protocol="grpc"}` drops to zero the moment the client goes down, while the same
gauge with `protocol="rest"` stays at one until the request window is over.

`stream-enabled: true` also delivers in milliseconds, but for a different reason, and the difference matters when
reading a log. Streaming does not release the request either. The orphaned request stays parked and keeps being
counted. The job is simply pushed to a registered stream before the parked request can claim it. In a measurement
with streaming on the worker which goes away and a plain poll on the one which survives, the job was swallowed
anyway and arrived after 20.1 seconds. With streaming on the surviving worker it arrived at once, although the
orphaned request was still there. So streaming hides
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

- an ordinary restart takes a few seconds longer than it did; that is the price of the first job arriving at once.
  `shutdown-grace` keeps it bounded, and `PT0S` waives both this wait and the handler drain,
- a process which is killed rather than asked to stop cannot pay it. After a `SIGKILL` the request stays at the
  cluster, and a workflow started within the next ten seconds waits for its lock. Where restarts are fast and
  frequent, a shorter `job-timeout` for the affected tasks bounds what that costs. `prefer-rest-over-grpc: false`
  removes the case, and `stream-enabled: true` keeps you from noticing it. Both have a price in what else they
  decide: gRPC is not the transport the Camunda client recommends, and streaming wraps the execution slots in a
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
but only by giving up. The client then closes while a request is still parked, and that is exactly what the wait
is there to prevent. Lower `request-timeout` where restarts have to be quicker, and keep `shutdown-grace` above it.

### When the cluster says it is busy

A Camunda 8 cluster which cannot keep up rejects commands rather than queueing them. On gRPC that arrives as
`RESOURCE_EXHAUSTED`, on REST as HTTP 503 with the same name as its title. Nothing in the Camunda client repeats
either of them. Its gRPC retry policy is off by default, and switching it on is a channel setting which does nothing
for REST, the transport this adapter prefers. Measured against a single node, 19,433 of 20,000 commands came back
rejected at the caller. [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#9-what-a-job-command-may-repeat-and-how-long-it-may-keep-trying)

For everything VanillaBP sends after a commit, that does no harm, because the outbox repeats it. The command a job
handler sends BACK to the cluster had nobody to repeat it, and that one hurts. The completion of a task whose work
was already committed used to end up in the client's fail path, so a busy cluster cost the job one of its
retries. Under sustained load it walked a job into an incident although every attempt of it had succeeded.

The adapter repeats those commands itself now, all four of them: the completion of a job, the BPMN error of a
`TaskException`, the fail command and the lock renewal of an open asynchronous task. Two limits bound the repetition,
and the tighter one wins.

The first is the job's remaining lock. That is the real deadline, and it is read from the job's own deadline rather
than from the configured `job-timeout`, which says how long the lock was granted for and not how much of it is left.
Retrying past it would hand the job to another worker while this one is still pushing.

The second is a count of five attempts, with waits of 50, 80, 128, 205 and 328 milliseconds between them. The waits
grow by a factor of 1.6, with a tenth of random jitter, under a ceiling of five seconds which the sequence never
reaches. These numbers are the client's own, taken from its activation backoff, so that backoff means one thing here
and not two. The small count keeps the whole sequence below half a second, and that is the point: a waiting handler
occupies one of the `worker-threads` execution slots, and a slot which waits delivers nothing.

Once the bound is reached the adapter logs a WARN naming the job, the task and what stopped the retry, and then fails
the job exactly the way it did before. The retry changes how hard the adapter works to avoid that ending, nothing
about the ending itself.

The list of answers the adapter treats as permanent is short: HTTP `400`, `403`, `405` and `501` with their gRPC
equivalents `INVALID_ARGUMENT`, `PERMISSION_DENIED` and `UNIMPLEMENTED`, a task id which is not a number, and a job
which is gone (HTTP `404`, gRPC `NOT_FOUND`). Everything else is repeated, backpressure and every other 5xx included,
because a repetition can only cost time. The gone job is the interesting entry. A redelivery whose twin completed the
job first is an ordinary at-least-once event which the adapter tolerates with a WARN. Firing five commands at a job
which no longer exists would turn it into a storm. The same list decides what the outbox repeats, so the two
directions cannot drift apart. The outbox adds two answers to it, for the start only, see
[when a start is refused for good](#when-a-start-is-refused-for-good).

A shutdown ends a retry immediately. While the workflow module is going down the job is left to its lock instead of
being failed (see [above](#a-restart-while-work-is-in-flight)), and a retry loop must not hold the drain up either.

What this deliberately does not do is switch the client's gRPC retry policy on. Its configuration resource is found
on a plain class path and inside a `java -jar` fat jar. It is not found when a child class loader loads the client,
and a Spring Boot executable jar does exactly that. The client then logs one INFO and keeps reporting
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

Messages name property KEYS only. Values, especially credentials like `client-secret`, are never echoed. Code which
uses a degraded adapter at runtime still gets a failure message which says what to do.

### A cluster which cannot be searched

Everything the connection checks above look at is configuration, so they run before anything is reached. Whether
the cluster answers a SEARCH is a question for the cluster itself, and it is asked while a workflow module deploys,
after the start has waited for its cluster. A cluster which refuses ends the boot there, with a message naming both
reasons and both ways out, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).
The order matters: a cluster which is merely booting alongside your application answers nothing yet and must not
be mistaken for one which refuses. That is why the wait comes first and the question after it.

The `deployment-failure` policy above applies to this refusal like it does to a failed deployment. This lets an
application migrate AWAY from a cluster like that: the new BPMS serves the workflows, the old adapter warns
and serves nothing. The next start then asks for one more property, because an adapter which deployed nothing
cannot answer the BPMS election either: a workflow module serving both adapters needs
`vanillabp.workflow-modules.<workflow-module-id>.election.guessing-adapters: ACCEPTED`, and the message naming it comes from
VanillaBP's own election check.

### A cluster which is not there yet

Building the client contacts nothing, so an application boots past a cluster which is down. What
does not get past it is the deployment: the BPMN resources of every workflow module are deployed
while the application starts, and a cluster which cannot be reached ends the start.

The most common reason for that is a cluster booting together with the application, so the start
waits for it. Before its first round of requests, the adapter asks for the cluster's topology and
gives it `startup-wait` to answer. The rounds are the tenant check, the deployment, the question
whether the cluster can be searched and the version queries of the startup check. All of them fail
together while a cluster is still coming up. Waiting once covers all four rounds; repeating one of
them would have covered only one.

While it waits you are not left guessing. One line falls before the first attempt:

```
INFO  Camunda8[myengine]: waiting for cluster http://localhost:8080 for PT10M ...
```

and one every few seconds after it, carrying the time gone and the cluster's last answer:

```
INFO  Camunda8[myengine]: still waiting for cluster http://localhost:8080 - PT10S of PT10M gone, last answer: java.net.ConnectException: Connection refused
```

That last part is why ten minutes are affordable. A wrong address says "connection
refused" or "unknown host" in the first line it writes, so nobody sits out a deadline to find out
what a typo did. An answer the cluster is going to repeat (a rejected request, a tenant it
refuses) ends the start at once rather than at the end of the wait. And when the deadline does
pass, the start ends naming the address, how long it waited and what the cluster last said.

Set `startup-wait: PT0S` where you want the old behaviour, a start which fails on the first round
it cannot make. A pipeline which checks that a start fails fast against a cluster which is
deliberately absent wants exactly that.

A cluster which breaks down in the MIDDLE of a deployment still ends the start, and that stays as
it is: this is not a cluster coming up, it is one going down.

## Several clusters side by side

The same type may be configured under several ids (an old and a new cluster during a migration), and they have to
address DIFFERENT systems, otherwise VanillaBP's BPMS election would ask the same cluster twice. This adapter decides what
"different" means:

- **self-managed:** a different `rest-address` (or `grpc-address`), or the same address with different
  credentials, which is how one cluster serves two applications with separate accounts,
- **SaaS:** a different COMBINATION of `cluster-id` and `client-id`. Addressing ONE cluster with two different
  OAuth clients is a legitimate setup (separated permissions or quotas per workflow module), so the client id
  counts as a distinction,
- a different `tenant-id` also makes two ids distinct (different multi-tenancy tenants of one cluster).

Two ids whose relevant keys are identical fail the boot with a guiding message naming the key to change.

## What an operator gets to see

Everything VanillaBP measures for every BPMS is described in
[Observability](https://github.com/vanillabp/adapter-platform-integration/wiki/Observability): the delivery
counters, the delivery timer, the outbox and the MDC (Mapped Diagnostic Context) keys around every delivery. This
adapter adds meters which only make sense for Camunda 8 and a health check of its own, and it says in the log when
a task probe finds nothing and when a start cannot happen at all.

### When a task is unknown to the cluster

Before VanillaBP completes or cancels a task, it asks this adapter whether the cluster still has it. The answer
"no" ends the call with a `WorkflowNotFoundException` right away. A task is an exact question, so there is no
waiting for the query API to catch up. The adapter writes one INFO line whenever it gives that answer, and the line
says which of the two reasons it was. Either the cluster reports the key in another scope. That happens when a
second adapter id addresses the same cluster, and the line names the scope it reported next to the scopes this
adapter asked about. Or the cluster refused the probe's own command, and the line names the code and the
reason it refused with. That line is the first thing to read when a push or a completion fails with a task nobody
can find any more.

### What an incident says

When your code throws, the adapter fails the job. The cluster raises an incident at once, or, where the element
writes `retries`, once they are used up (see [above](#a-task-is-retried-only-where-the-model-asks-for-it)).
The text of that incident is what an operator reads in Operate. By default it is one line: the type of the exception
and its message, for example `java.lang.IllegalStateException: the order is locked`. The type is there because a
`NullPointerException` alone would just say `null`.

With `report-errors-as-stack-trace: true` the incident carries the stack trace as well:

```yaml
vanillabp:
  workflow-modules:
    loan-approval:
      adapters:
        myengine:
          report-errors-as-stack-trace: true
```

The key can be set at the adapter, a workflow module, a workflow and a task, and the most specific value wins in
both directions. Its default is `false`. The text then starts with the chain of causes, one line each, with the
innermost cause last. The stack trace follows. The cluster keeps 4000 characters of an incident text, and a
stack trace of Spring is often longer than that. So the adapter cuts the text itself, at the end of the stack
trace, and a last line says so. The cause at the top is never the part that gets lost.

The key holds for every job which runs your code: a service task, the notification about a user task, a listener
you modelled, a start event the cluster fires and the end of a workflow. One answer keeps its single line anyway:
a job about a workflow this application does not own. Its message already says everything there is to say.

VanillaBP 1 had the key at the workflow-module level only, and wrote the stack trace without the chain in front
of it. A configuration written for version 1 keeps working.

### A job nobody fetches

The incident above needs somebody who fails the job. Some jobs never meet anybody: a connector on a cluster with
no connector runtime, a user task without `zeebe:userTask`, a job type written as an expression, the job worker
flavour of an ad-hoc subprocess, a listener no method names. The boot refuses most of these where one of your
`@WorkflowService` classes claims the process. A connector you allowed with `allow-connectors`, a process none of
your classes claims, or a task marked `implemented-externally` whose worker is not running can still bring a
workflow to such an element.

Such a job never becomes an incident. A job loses a retry only when a worker fails it. A job nobody fetches is
never failed, so it keeps all of its retries, and the cluster has no other reason to raise an incident. The
workflow waits at the element until something takes the job. Nothing ends that wait on its own.

Measured against `camunda/camunda:8.10.6` on 2026-10-29, one workflow per case, watched for fifteen minutes:

| The job                                                    | Retries at the start | Retries after 15 minutes | Incident |
|------------------------------------------------------------|----------------------|--------------------------|---|
| service task without `retries`                             | 3                    | 3                        | none |
| service task with `retries="5"`                            | 5                    | 5                        | none |
| connector (`io.camunda:http-json:1`), no connector runtime | 3                    | 3                        | none |
| user task without `zeebe:userTask`                         | 1                    | 1                        | none |
| job type written as an expression                          | 3                    | 3                        | none |
| fetched four times by a worker which never answered        | 3                    | 3                        | none |

The last row is a worker which takes the job and then dies. Its lock ran out four times, and each time the job
came back with its retries untouched. A lock which runs out is not a failure either.

Every one of these workflows stayed `ACTIVE`, with `hasIncident: false`, and the element stayed `ACTIVE` as well. So
nothing raises an alarm. The cluster sees a healthy workflow. Your application never saw the job, so its log and the
[meters of this adapter](#the-meters-this-adapter-adds) say nothing about it.

This is how you find such a workflow:

- In Operate it is active, its token sits on the element, and there is no incident. The only sign is time: the
  workflow has been there far longer than the task ever takes.
- The job search of the cluster, `POST /v2/jobs/search`, lists the job with `state` `CREATED`, an empty `worker`,
  no `deadline`, and a `lastUpdateTime` equal to its `creationTime`. Filter by the job `type` you suspect, or by
  `processInstanceKey`. A job a worker took and then dropped shows `TIMED_OUT` and the name of that worker instead.
  But a job a worker holds right now looks exactly like one nobody fetches: the search does not show an activation.
  Measured against `camunda/camunda:8.10.7` on 2026-11-01, half a minute after a worker took the job. So the
  fields alone prove nothing. The sign is time again: a `CREATED` job far older than its task ever takes.
- A user task without `zeebe:userTask` does not show up in the user task search at all. Its job is the only trace.

There is nothing to retry in Operate, because there is no incident to resolve. Start whatever serves the job type,
or cancel the workflow, or migrate it to a process version whose element your application serves.

### When a start is refused for good

`startWorkflow` commits your aggregate and hands the start to the outbox, which sends it to the cluster after the
commit. Most answers of a cluster are worth another attempt, so the outbox repeats the start until the entry is
blocked. Two of them are not, and for those the adapter blocks the entry after the first attempt:

- the cluster does not hold the process. Your workflow module was deployed somewhere else, or this application talks
  to a cluster which never received it;
- the model has no plain start event. Somebody changed it to start on a message or on a timer while your code still
  calls `startWorkflow`.

Neither of them goes away while your application waits. Without this rule the start would be repeated for hours
before the entry blocks anyway. What you get instead is one ERROR naming the workflow, the aggregate and what the cluster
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
anything. The gap between activated and handled is the queue in front of your execution slots. The `job.type` tag
is what the worker subscribes to, so it is the SCOPED job type wherever
[name-clash avoidance](#keeping-workflow-modules-apart) prefixes it.

The five gauges are the picture worth having open during a load test. Slots in use sitting at the configured
number while jobs wait means the application is the bottleneck, and raising `worker-threads` is the answer.
Slots idle while the delivery counter of the platform stays flat means the cluster has nothing for you, or the
workers are not subscribed to what it has. Slots in use at the configured number next to an overdue handler is
neither. It is [a handler which never returns](#a-handler-which-never-returns), and it is the pair to alert on.

All five are there in both execution models, because the adapter owns the executor in each of them. An adapter which
booted degraded has no client and therefore no executor; there only
`vanillabp.camunda8.execution.slots.configured` is published and the other four are absent rather than guessed.

None of these seven costs anything to read. The counters are incremented by the client as it works, and the gauges
read what this adapter holds in memory, so what you collect is the value at that instant however often you
collect it. That matters because VanillaBP promises this for every metric: a metric whose value would cost a query is held
for `vanillabp.metrics.gauge-cache` instead of being measured on every collection, which is described under
[looking is free](https://github.com/vanillabp/adapter-platform-integration/wiki/Observability#looking-is-free).
No meter of this adapter needs that cache today.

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
and counts the workflows still running on it. All three are searches. That is one of the
reasons this adapter needs a cluster it can search, and it is why a start asks as many
questions on the last day as on the first.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#13-a-start-asks-the-cluster-for-numbers-and-asks-as-many-of-them-on-the-last-day-as-on-the-first)

That model is read for more than the tasks of a version. The elements which can put a second token into a running
workflow come from it too, so the warning about two branches writing one workflow aggregate reaches an older
version whose parallel gateway your newest model no longer has. Those workflows run longest of all. A warning read
only off the model you deploy today missed exactly the case which lasts longest.

Deleting a process definition ends what is reported about it. Camunda 8 does not really
remove a deleted definition. It marks it `DELETED` and keeps answering searches with it,
so this adapter asks for definitions in the state `ACTIVE` only
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#15-the-adapter-sees-process-definitions-in-the-state-active-and-no-others).
So deleting the version nobody serves any more works as a fix, from the next start on.

### A process id you declare without a model

Renaming a BPMN process leaves its old id in the cluster, with every version ever deployed under it and with the
workflows still running on them, and
`@WorkflowService(secondaryBpmnProcesses = @BpmnProcess(bpmnProcessId = "<old id>"))` is how your application says
that it answers for both names. Whether those workflows keep running depends on one thing here: the name their jobs
carry.

Under `by-adapter` and under `none` a job type is the plain task definition, so the workers of the processes you
deploy fetch the jobs of the old id like any other and there is nothing to do. Under `use-prefix` a job type is
`<workflow-module-id>__<bpmn-process-id>__<task-definition>`, which means the jobs of the old id are named after the OLD id. The adapter opens one
more worker per name they carry: it asks VanillaBP which ids your module declares without a model and which task
definitions your `@WorkflowTask` methods serve for each of them, and composes the job types the same way the deployment
composed its own. The log of every start says which workers were opened for which declared id, or that
none were needed.

Composing those names is not the same as reading them off the models the cluster holds, and composing is what the
adapter does today.
[(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#19-a-declared-process-id-is-served-from-what-the-application-serves-and-from-the-models-the-cluster-holds)
The cost shows in two places. Know them before you delete the old BPMN file.

A `@WorkflowTask(id = "Activity_approve")` method names no task definition, and composing a job type from an element
needs the model, so those workflows are not reached at all. The start reports it and names the two ways out: wire
the method by `taskDefinition`, or keep deploying the old model under its old id until its workflows have ended. A
multi-instance task of the old model is the second case: `@MultiInstanceElement` and its siblings are answered from
the elements of the models your module deploys, and this one is not among them, so keep both models deployed while
such a workflow runs.

For the same reason, those workers also fetch every variable instead of the derived list a worker of a deployed
process asks for. It costs bandwidth, nothing else.

A `@WorkflowStartedByBpms` method you keep for the old id is checked as well, and it has to be. Nothing wires that
id while your application boots, so without the cluster's help nothing would check such a method, while the
cluster may fire the old model's timer every day. The adapter reads the start events of the versions the cluster
holds under the declared id and hands them to VanillaBP. VanillaBP then says clearly where no held version starts
on the event your method names. Where the cluster cannot be asked, the start says nothing about it rather than complaining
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
a stack trace at the first boot of an application until somebody named it. So the adapter's pipeline does not stop
at a successful image build: it runs the binary against a real cluster on every push. Measured on 2026-08-25 against
the 8.9 line: Mandrel 25.0.4 produced a 101 MB binary in one and a half minutes on twelve cores.

Configuration is read when the binary runs, not when it is built. Everything under `vanillabp.*` reaches the
running binary: as a system property, as an environment variable, and out of a profile section of a configuration
file inside the image, with `-Dquarkus.profile=<name>` on the binary. What stays fixed is Quarkus' own build-time
configuration, which is why Quarkus warns when the profile of the run differs from the profile the image was built
with: *the profile 'prod' used to build the native image is different from the runtime profile*. So one image serves
several clusters or tenants, and only a profile which changes what Quarkus decides while building (a datasource
kind, an extension) needs an image of its own.

One thing an image cannot do is documented as a
[deviation](Deviations#a-native-image-decodes-gzip-and-deflate-only): the HTTP client's optional compression
libraries are not part of it.
