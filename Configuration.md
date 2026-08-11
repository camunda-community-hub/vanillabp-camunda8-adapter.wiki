# Configuration

Each adapter instance is connected to a cluster through VanillaBP's canonical per-adapter configuration location
`vanillabp.adapters.<id>.*` (see
[Configure the adapters](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-adapters)).
The adapter ID identifies an adapter *instance*, and the same type may be configured several times with different
ids. That is the central migration scenario, e.g. an old on-prem cluster and a new SaaS cluster side by side.

## Connecting to a cluster

| Property | Applies to | Required | Description |
|---|---|---|---|
| `vanillabp.adapters.<id>.type` | both | only if the id is not `camunda8` | must be `camunda8`; defaults to the adapter id |
| `vanillabp.adapters.<id>.mode` | both | no (default `self-managed`) | `self-managed` or `saas` |
| `vanillabp.adapters.<id>.rest-address` | self-managed | yes (unless `prefer-rest-over-grpc=false`) | REST API address, e.g. `http://localhost:8080` |
| `vanillabp.adapters.<id>.grpc-address` | self-managed | only if `prefer-rest-over-grpc=false` | gRPC address, e.g. `http://localhost:26500` |
| `vanillabp.adapters.<id>.prefer-rest-over-grpc` | self-managed | no (default `true`) | use the REST API (recommended) or gRPC |
| `vanillabp.adapters.<id>.cluster-id` | saas | yes | SaaS cluster ID |
| `vanillabp.adapters.<id>.region` | saas | yes | SaaS region |
| `vanillabp.adapters.<id>.client-id` | saas | yes | OAuth client ID |
| `vanillabp.adapters.<id>.client-secret` | saas | yes | OAuth client secret |
| `vanillabp.adapters.<id>.accept-unscoped-identifiers` | both | no (default `false`) | states that your identifiers are unique across all workflow modules, which silences the WARN logged while the mode `none` applies |
| `vanillabp.adapters.<id>.tenant-id` | both | no | names the multi-tenancy tenant used by the mode `by-adapter` (default: the workflow module id). Configuring it while no level uses `by-adapter` fails the boot, because the deployment would ignore the name |

Example (self-managed):

```yaml
vanillabp:
  prioritized-adapters:
    - myengine
  adapters:
    myengine:
      type: camunda8
      mode: self-managed
      rest-address: http://localhost:8080
```

## Several clusters side by side

The same type may be configured under several ids (an old and a new cluster during a migration), and they have to
address DIFFERENT systems, otherwise VanillaBP's BPMS election would ask the same cluster twice. What "different"
means is decided by this adapter:

- **self-managed:** a different `rest-address` (respectively `grpc-address`),
- **SaaS:** a different COMBINATION of `cluster-id` and `client-id`. Addressing ONE cluster with two different
  OAuth clients is a legitimate setup (separated permissions or quotas per workflow module), so the client id
  counts as a distinction,
- additionally a different `tenant-id` makes two ids distinct (different multi-tenancy tenants of one cluster).

Two ids whose relevant keys are identical fail the boot with a guiding message naming the key to change.

## Timeouts

| Property | Default | Scope | Description |
|---|---|---|---|
| `job-timeout` | `PT5M` | adapter, workflow module, workflow, task | how long a delivered job stays locked for the worker |
| `async-task-timeout` | `P14D` | adapter | how long an open `@TaskId` task's job lock is extended |

`job-timeout` is a task-scoped property and can be configured at
[all four levels](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#task-scoped-adapter-configuration),
where the most specific configured value wins:

```yaml
vanillabp:
  adapters:
    myengine:
      type: camunda8
      job-timeout: PT5M           # adapter level (base)
      async-task-timeout: P14D    # adapter level only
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
                  job-timeout: PT10S  # per task (task definition)
```

See [Workflow tasks](Workflow-tasks) for how to choose these values and for the one-worker-per-job-type
limitation.

## Boot behavior

Every configured adapter instance's connection configuration is validated **at startup**:

- **entirely unconfigured** → the application still boots, and a guiding WARN names the adapter id and the exact
  keys to add (e.g. `vanillabp.adapters.myengine.rest-address`);
- **inconsistent** (e.g. `mode: saas` without `cluster-id`) → the boot FAILS naming the missing keys, unless the
  adapter is nowhere first in any prioritized-adapters list and its `deployment-failure` policy is `warn`. Then
  the application boots degraded with a warning, because during a migration the old BPMS must not block the boot;
- **fully configured** → the client is built eagerly at startup (building never contacts the cluster).

Messages name property KEYS only. Values, especially credentials like `client-secret`, are never echoed. Using an
unconfigured adapter at runtime keeps a guiding failure message as a backstop.

## BPMN deployment

On startup the BPMN resources of each workflow module are deployed in a single deploy command per module. Which
scope they land in is decided by the
[name-clash-avoidance mode](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#how-name-clashes-are-avoided):

| Mode | Deployment | Job workers |
|---|---|---|
| `by-adapter` | into a **tenant named after the workflow module**, the version-1 behavior. `vanillabp.adapters.<id>.tenant-id` overrides the name (one tenant for several modules) | subscribe for that tenant |
| `use-prefix` | into the **default tenant**, with prefixed identifiers instead: process ids, message names, error codes, signal/escalation names, **job types and the user-task form reference** (the latter two additionally scoped by their BPMN process) | subscribe for the prefixed job types |
| `none` (default) | into the default tenant, nothing prefixed, so your identifiers have to be unique across modules | subscribe for the plain job types |

Prefixing is what makes tenants avoidable, which matters because Camunda licenses per tenant. It is transparent:
your BPMN, your business code and your configuration keep the plain identifiers, and the adapter translates at every
boundary (starting a workflow, correlating a message, throwing a BPMN error, delivering a job, the viewer API).

**A cluster without multi-tenancy rejects tenant ids.** A cluster started from the stock image has multi-tenancy
switched off, which is why this adapter defaults to `none` instead of `by-adapter`: an application which configures
nothing boots and deploys. Choose `by-adapter` only on a cluster with multi-tenancy enabled.

Since `none` keeps nothing apart, the adapter logs a **WARN per workflow module** as long as it applies, whether
configured or as the default, naming what Camunda 8 offers instead:

```
Workflow module 'loan-approval' is deployed to Camunda 8 (adapter 'camunda8') with name-clash-avoidance 'none'
(nothing is configured, so the adapter's default applies). Its identifiers reach the cluster as they are - ...
  vanillabp.adapters.camunda8.name-clash-avoidance: use-prefix   # VanillaBP prefixes the identifiers, no tenant needed
  vanillabp.adapters.camunda8.name-clash-avoidance: by-adapter   # a tenant per workflow module - only on a cluster with multi-tenancy enabled
A third option is a Camunda 8 cluster per workflow module, configured as one adapter id per cluster. ...
```

An application whose identifiers are unique across all of its workflow modules, the usual case for a single module,
can leave it at `none` and say so once:

```yaml
vanillabp:
  adapters:
    camunda8:
      accept-unscoped-identifiers: true   # yes: unique across all workflow modules
```

The warning is then gone (a DEBUG line remains). This is an acknowledgement, not a log-level setting: with a wrong
one, two workflow modules address the very same processes and jobs and nothing says so any more.

### The cluster is asked about the tenant

Where `by-adapter` applies, the adapter looks the tenant up in the cluster BEFORE deploying, so the two ways this can
go wrong are named as VanillaBP properties instead of as the engine's rejection:

- **multi-tenancy switched off** on the cluster: the boot fails asking for `use-prefix` or `none`, or for a cluster
  with multi-tenancy enabled. Without this check the deploy command answers `Failed with code 400: 'Bad Request',
  detail: Expected to handle request Deploy Resources with tenant identifier 'loan-approval', but multi-tenancy is
  disabled` - true, but it names no property to change;
- **the tenant does not exist** on the cluster: the boot fails naming the tenant, where the name comes from (the
  workflow module id unless `tenant-id` says otherwise) and how to proceed - create the tenant, point at an existing
  one, or deploy without a tenant.

Only an answer of the cluster counts. An unreachable cluster or a timeout is left to the deployment itself, which
runs into it right after and reports it as the connection problem it is.
