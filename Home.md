## VanillaBP adapter for Camunda 8

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to a
[Camunda 8](https://camunda.com/platform/) cluster (SaaS or self-managed) without the business code depending on
the Camunda API. Camunda 8 is a **remote, eventually consistent** engine: it cannot join your database
transaction, so VanillaBP's two-phase start and its transaction outbox apply, see
[Transactional behavior](Transactional-behavior).

Everything not specific to Camunda 8 (workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
migration, Spring Boot / Quarkus setup) is documented in the
**[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)**. Read that first. This wiki
only adds what is Camunda 8 specific.

### Contents

1. [Getting started](#getting-started)
1. [Configuration](Configuration) — connecting to a cluster, all keys below `vanillabp.adapters.<id>.*`
1. [Workflow tasks](Workflow-tasks) — job workers, timeouts, retries, user tasks
1. [Message correlation](Message-correlation) — subscription injection, message TTL, idempotency
1. [Transactional behavior](Transactional-behavior) — two-phase start, at-least-once, awareness probes
1. [Viewing workflows](Viewing-workflows) — definitions, BPMN XML and history (and what secondary storage adds)
1. [Modelling BPMN for Camunda 8](#modelling-bpmn-for-camunda-8)

## Getting started

### Spring Boot

One dependency; it transitively pulls in the platform-neutral adapter core and the VanillaBP Spring Boot
integration:

```xml
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda8-adapter-spring-boot</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
```

### Quarkus

Both VanillaBP and the adapter are Quarkus extensions, so both have to be added explicitly:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>vanillabp-quarkus-integration</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda8-adapter-quarkus</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
```

### Minimal configuration

The adapter provides the VanillaBP adapter *type* `camunda8`. If Camunda 8 is the only BPMS of your application,
**adding the dependency is almost the whole configuration**: the adapter is derived from the classpath (its id is
the type `camunda8`), your workflow modules are found by their descriptors and their BPMN is read from the
[conventional location](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#where-vanillabp-looks-for-bpmn-files)
`classpath*:<workflow-module-id>/processes/camunda8`. Only the cluster's connection cannot be guessed:

```yaml
vanillabp:
  adapters:
    camunda8:
      rest-address: http://localhost:8080
```

Give the adapter instance a **custom id** whenever the id is not the type, e.g. to run an old and a new cluster
side by side. Then the type and the priority list are required:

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

All connection keys (self-managed and SaaS) are documented on the [Configuration](Configuration) page. An
application whose adapter is not configured yet still boots, and a guiding warning names the exact keys to add.

Because Camunda 8 is remote, the application also needs a **phase-two outbox**. It works out of the box on JPA /
JDBC and MongoDB setups; see
[Configure the transaction outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).

## Supported Camunda version

This adapter targets Camunda **8.8.x** and uses the plain Java client `io.camunda:camunda-client-java`, **not**
Camunda's Spring SDK / Spring Zeebe: VanillaBP does the platform wiring and configuration itself, so a client
carrying its own platform integration would conflict with it. (The deprecated `io.camunda:zeebe-client-java` is
avoided on purpose.)

## Modelling BPMN for Camunda 8

Model with the [Camunda Modeler](https://camunda.com/download/modeler/) (Camunda 8 / *Cloud* diagrams) or
[Camunda Web Modeler](https://camunda.io). The BPMN elements Camunda 8 supports are documented in the
[Camunda 8 BPMN reference](https://docs.camunda.io/docs/components/modeler/bpmn/bpmn-coverage/).

VanillaBP narrows this down considerably, because the workflow aggregate, not process variables, is the source
of truth:

- **Tasks** are wired by the `zeebe:taskDefinition` type, see [Workflow tasks](Workflow-tasks).
- **User tasks** are Camunda-managed user tasks (`zeebe:userTask`) with an EXTERNAL form reference, and that
  reference is the task definition.
- **Message catch events** need no `zeebe:subscription` correlation key. The adapter injects one pointing at the
  aggregate ID variable at deployment. See [Message correlation](Message-correlation).
- **Expressions** (FEEL) in gateways, timers and multi-instance collections read process variables. Since this is a
  remote BPMS, everything the aggregate shares is pushed as process variables (by default all of it, narrowed with
  `@SyncWithBPMS`/`@NoSyncWithBPMS`, see [Workflow tasks](Workflow-tasks#sharing-workflow-aggregate-data)), plus
  the technical variable carrying the aggregate's ID. Model decisions as explicit boolean aggregate attributes
  rather than as raw data, see
  [Decoupling BPMN from the data model](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#decoupling-bpmn-from-the-data-model).

## Workflows the cluster starts itself

A process with a **timer or signal start event** runs without anybody calling `startWorkflow`. While deploying, VanillaBP adds an **execution listener to that start event** (event type `end` - the cluster rejects `start` listeners on start events, and an `end` listener still gates the transition, so nothing of the process runs before the listener job is completed).

The listener job builds the [workflow aggregate](https://github.com/vanillabp/adapter-platform-integration/wiki/Starting-workflows) and completes with the aggregate-ID variable plus the values shared per `@SyncWithBPMS` - the same variables a start through `ProcessService` would write.

The aggregate's ID is the **process instance key**, not the timer's scheduled time: the cluster does not report that time to the listener, and the instance key survives a retried listener job, so a redelivery finds the aggregate instead of building a second one.

**Conditional start events do not exist in Camunda 8.** A model carrying one is rejected by the cluster while deploying.


## Signals

`ProcessService.sendSignal(name)` broadcasts through the cluster's `BroadcastSignal` command **after the local transaction was committed** - the broadcast rides an outbox entry, so a rolled-back transaction never reaches the cluster.

Two things follow from what the command offers: no payload travels with a signal, and there is nothing to deduplicate it by (unlike a message, which VanillaBP can give a message id). A redelivered outbox entry therefore broadcasts a second time.


## Telling the application that a workflow ended

Where a workflow service declares a `@WorkflowEnded` method, VanillaBP adds an `end` execution listener to the PROCESS element while deploying, and opens a worker for it. The job is activated after the last element completed, and its completion lets the instance disappear.

The cluster runs end listeners of COMPLETED instances only, so this adapter reports `COMPLETED` and never `TERMINATED` - a cancelled instance is removed without running them. And since the listener sits on the process, the job does not say which end event was reached.
