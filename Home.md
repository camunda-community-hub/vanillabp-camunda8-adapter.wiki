## VanillaBP adapter for Camunda 8

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to a
[Camunda 8](https://camunda.com/platform/) cluster (SaaS or self-managed) without the business code depending on
the Camunda API. Camunda 8 is a **remote, eventually consistent** engine: it cannot join your database
transaction, so VanillaBP's two-phase start and its transaction outbox apply.

Everything not specific to Camunda 8 (workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
migration, Spring Boot / Quarkus setup) is documented in the
**[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)**. Read that first. This wiki
only adds what a user of THIS adapter has to know:

1. [Getting started](#getting-started)
1. [Configuration](Configuration) — connecting to a cluster, all keys below `vanillabp.adapters.<id>.*`, and what your BPMN model has to look like
1. [Deviations](Deviations) — where this adapter does not deliver what VanillaBP promises
1. [Cluster APIs](Cluster-APIs) — every call this adapter makes against a cluster and what it is for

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

**Give the cluster its secondary storage.** Several operations need the cluster's query API, and without it they
degrade or fail, see [Deviations](Deviations#a-cluster-without-secondary-storage-cannot-be-asked-about-workflows).
Which calls those are, and every other call this adapter makes, is listed on [Cluster APIs](Cluster-APIs) - the
page to hand to whoever unlocks endpoints in your setup.

## Supported Camunda version

This adapter targets Camunda **8.8.x** and uses the plain Java client `io.camunda:camunda-client-java`, **not**
Camunda's Spring SDK / Spring Zeebe: VanillaBP does the platform wiring and configuration itself, so a client
carrying its own platform integration would conflict with it. (The deprecated `io.camunda:zeebe-client-java` is
avoided on purpose.)
