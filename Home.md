> [!IMPORTANT]
> **Version 2 of this adapter has moved to [vanillabp/camunda8-adapter](https://github.com/vanillabp/camunda8-adapter).**
> It is developed and released there, under the Maven groupId `io.vanillabp`. This repository
> only keeps version 1 (`org.camunda.community.vanillabp`, up to 1.10.0) and will be archived.

## VanillaBP adapter for Camunda 8

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to a
[Camunda 8](https://camunda.com/platform/) cluster (SaaS or self-managed) without the business code depending on
the Camunda API. Camunda 8 is a **remote, eventually consistent** engine: what you read from it can lag behind
what it did, and it cannot join your database transaction. So VanillaBP's two-phase start and its transaction outbox
apply.

**The cluster has to be one this adapter can search.** Everything VanillaBP asks about a running workflow is a
search. So the cluster needs secondary storage (`camunda.data.secondary-storage.type`), and the credentials you
configure must be allowed to read what the adapter asks for. If a cluster refuses, the adapter refuses it back
while the application deploys, with a message that names both reasons, see
[The cluster has to be one the adapter can search](Deviations#the-cluster-has-to-be-one-the-adapter-can-search).
A SaaS cluster has all of it. A self-managed one started from the stock image with
`CAMUNDA_DATA_SECONDARYSTORAGE_TYPE=none` does not.

Everything not specific to Camunda 8 (workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
(business process management system) migration, Spring Boot / Quarkus setup) is documented in the
**[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)**. Read that first. This wiki
only adds what a user of THIS adapter has to know:

1. [Getting started](#getting-started)<br>
   The dependencies per platform, and the smallest configuration which runs.
1. [Configuration](Configuration)<br>
   Connecting to a cluster, all keys below `vanillabp.adapters.<adapter-id>.*`, and what your BPMN model has to look like.
1. [What becomes of a shared value](What-becomes-of-a-shared-value)<br>
   What the cluster stores as itself, the decimal place it drops and the whole number it refuses.
1. [Deviations](Deviations)<br>
   Where this adapter does not deliver what VanillaBP promises.
1. [Cluster APIs](Cluster-APIs)<br>
   Every call this adapter makes against a cluster and what it is for.
1. [When the read model fails](When-the-read-model-fails)<br>
   What happens while the secondary storage is down or the exporter stands still, and what to do.
1. [A suspended workflow](A-suspended-workflow)<br>
   What your call and the outbox do while a workflow is suspended, from 8.10 on.
1. [What a handler may assume about its thread](#what-a-handler-may-assume-about-its-thread)<br>
   How many handlers run at once, and what blocking one of them costs.
1. [Sizing](Sizing)<br>
   What a job worker costs, how many of them your models open, and the two limits they run into.
1. [What a worker fetches](Configuration#what-a-worker-fetches)<br>
   Which process variables reach a job, and the one case you have to widen it.
1. [What an operator gets to see](Configuration#what-an-operator-gets-to-see)<br>
   The meters this adapter adds and the health check asking the cluster.
1. [Which release line to use](#which-release-line-to-use)<br>
   The adapter is published once per Camunda 8 minor version. Which one to pick.
1. [The Camunda client](#the-camunda-client)<br>
   The client bean the adapter builds, and what your own code may do with it.
1. [Extending the adapter](Extending-the-adapter)<br>
   What this adapter hands to code which plugs into its deployment pipeline.

**Coming from VanillaBP 1?** The platform wiki lists the keys of the version-1 Camunda 8 adapter and what they
became, key by key. It also lists the behaviours which changed underneath:
[Migrating from VanillaBP 1 to 2](https://github.com/vanillabp/adapter-platform-integration/wiki/Migrating-from-version-1).
This wiki describes version 2 and does not repeat the mapping.

## Getting started

The adapter's version ends with the Camunda 8 minor version it was built against. The examples below use the line
for 8.10, the newest one. [Which release line to use](#which-release-line-to-use) tells you which line your cluster
needs. On the 8.10 line your application pins one more dependency, see
[the one dependency the 8.10 line asks of you](#the-one-dependency-the-810-line-asks-of-you).

### Spring Boot

One dependency; it transitively pulls in the platform-neutral adapter core and the VanillaBP Spring Boot
integration:

```xml
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda8-adapter-spring-boot</artifactId>
  <version>2.0.0-8.10</version>
</dependency>
```

### Quarkus

Both VanillaBP and the adapter are Quarkus extensions, so both have to be added explicitly:

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>vanillabp-quarkus-integration</artifactId>
  <version>2.0.0</version>
</dependency>
<dependency>
  <groupId>org.camunda.community.vanillabp</groupId>
  <artifactId>camunda8-adapter-quarkus</artifactId>
  <version>2.0.0-8.10</version>
</dependency>
```

### Minimal configuration

The adapter provides the VanillaBP adapter *type* `camunda8`. If Camunda 8 is the only BPMS of your application,
**adding the dependency is almost the whole configuration**: the adapter is derived from the classpath (its id is
the type `camunda8`), your workflow modules are found by their descriptors and their BPMN is read from the
[conventional location](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#where-vanillabp-looks-for-bpmn-files)
`classpath*:<workflow-module-id>/processes/camunda8`. Without an address the adapter connects to a cluster on your
own machine, and a warning at startup says so. On the 8.10 line the adapter also has to know whether its jobs are
leased, because that cannot be taken back (see [`job-lease`](Configuration#a-job-somebody-else-holds)). Until
Camunda fixes a defect of its gateway, `do-not-use` is the safer value, and the examples use it. For any other
cluster you add its address:

```yaml
vanillabp:
  adapters:
    camunda8:
      job-lease: do-not-use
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
      job-lease: do-not-use
      rest-address: http://localhost:8080
```

All connection keys (self-managed and SaaS) are documented on the [Configuration](Configuration) page. An
application without a cluster address still boots, and the warning names the local address it uses and the key
which changes it, see [Boot behavior](Configuration#boot-behavior).

The snippet above sends no credentials. That only reaches a cluster whose authentication is switched off. A real
self-managed installation has it switched on, and then the adapter needs an `auth` block: see
[Proving who you are](Configuration#proving-who-you-are).

Because Camunda 8 is remote, the application also needs a **phase-two outbox**. It works out of the box on JPA /
JDBC and MongoDB setups; see
[Configure the transaction outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).

[Cluster APIs](Cluster-APIs) lists the calls the adapter makes. Hand that page to whoever unlocks endpoints in your
setup. The search API has to be among them, for the reason at the top of this page.

## What a handler may assume about its thread

Camunda 8 delivers work by polling job workers, and this adapter opens several of them per adapter id: one per task
definition, one per user-task lifecycle listener, one per start event the cluster fires itself, and one per process
whose end is reported. All of them share the execution slots of that adapter id. Your handlers live with what follows
from that [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#18-the-adapter-supplies-the-executor-and-a-worker-asks-for-work-only-while-a-slot-is-free):

- a `@WorkflowTask` method owns one slot for as long as it runs, from the transaction VanillaBP opens to the commit;
- every worker of one adapter id draws from the same slots, across every workflow module that adapter serves, so
  blocking inside a handler slows down work that has nothing to do with it;
- while every slot is busy, the workers of that adapter stop asking for work on purpose. A job they could not run
  would only wait for a slot while the lock it came with runs out. So the job stays in the cluster, where another
  instance of your application can take it;
- the number to size those slots against is the database connection pool, not the CPU: each running handler holds a
  connection for the length of its transaction.

The number is `vanillabp.adapters.<adapter-id>.worker-threads`, and
[How many handlers run at once](Configuration#how-many-handlers-run-at-once) says what to set it to and what the
virtual-thread mode changes. [Sizing](Sizing) puts it next to the other three numbers an operator asks for before
the start: what one worker costs, how many the models open, and how many HTTP connections the client keeps for
all of them. A job is delivered at least once, so a handler has to cope with being called again anyway, see
[a repeated delivery](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-repeated-delivery-does-not-run-your-handler-again).

Camunda 7 answers this question differently, since its engine runs inside your application. If you move between the
two, read the same section of the
[Camunda 7 wiki](https://github.com/camunda-community-hub/vanillabp-camunda7-adapter/wiki/Configuration#what-a-handler-may-assume-about-its-thread)
rather than assuming VanillaBP behaves the same everywhere.

## Which release line to use

The adapter is published once per Camunda 8 minor version, and the minor is part of the version. Take the line
of your cluster's minor version [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#11-the-client-an-artifact-was-built-against-is-the-minimum-cluster-version):

<!-- line-table: written by bin/wiki-line-table.sh from pom.xml -->
| Your cluster | Version to use | Client it is built against | Cluster the tests ran against |
|---|---|---|---|
| 8.8.x | `2.x.y-8.8` | `8.8.46` | `camunda/camunda:8.8.46` |
| 8.9.x | `2.x.y-8.9` | `8.9.28` | `camunda/camunda:8.9.28` |
| 8.10.x and above | `2.x.y-8.10` | `8.10.7` | `camunda/camunda:8.10.7` |
<!-- /line-table -->

The suffix exists because Camunda support accepts a client against a cluster of the same minor version, and
against a cluster one minor version newer while you upgrade. A cluster older than the client is not covered. So a
build fits a cluster of the minor version it was compiled against. A single artifact could not use what only the
newest cluster offers and still deliver bugfixes to you on 8.8.

The last column is what the nightly CI actually ran. A newer patch level of the same minor version is untested,
not unsupported.

At startup the adapter compares your cluster with the client it was built against. Only the minor version
counts. The start never stops because of it:

| Your cluster against the client | What the log says |
|---|---|
| same minor version | INFO |
| one minor version newer or older | WARN, at every start until you move |
| more than one minor version away | ERROR |

Each line names your cluster, the client, the release line, and the line which matches your cluster. For example:

```
WARN  Camunda8[c8]: cluster 8.9.16 is one minor version older than client 8.10.5 of adapter release line 8.10. Camunda support has not confirmed that a client works against an older cluster, and some calls may be refused. Either use adapter release line 8.9 (versions ending in '-8.9'), or upgrade the cluster to 8.10.
```

The version comes from the request with which the start waits for the cluster, see
[`startup-wait`](Configuration#a-cluster-which-is-not-there-yet). With `startup-wait: PT0S` the start does not
ask, and a line says so. An adapter id with nothing to deploy does not ask either. The health check always shows
the cluster's version as `gatewayVersion`.

The methods you can call are the same on every line, and a build check enforces it, so you never have to read a
version suffix to find out what exists. Where your cluster cannot do something, the call fails with a message
that names your line. `cancelUserTask` is an example.

### The one dependency the 8.10 line asks of you

On `2.x.y-8.10` your application pins `protobuf-java` itself:

```xml
<dependency>
  <groupId>com.google.protobuf</groupId>
  <artifactId>protobuf-java</artifactId>
  <version>4.36.2</version>
</dependency>
```

The 8.10 client ships protocol code generated against protobuf 4.36.2. Protobuf refuses a runtime older than the
code linked against it. Spring Boot 4.1 manages 4.35.1 and Quarkus 3.39 manages 4.35.0. A BOM (bill of materials)
your application imports wins over anything the adapter brings, so the adapter cannot do this for you.

Without the pin your application does not start. The adapter checks the protobuf runtime while it validates its
configuration and stops the boot with a message naming the version to pin and where to put it. Before that the
application started and died on its first command to the cluster, with `Detected incompatible Protobuf
Gencode/Runtime versions` and no hint at all.

Read the number from the client of the line you use rather than from here: it is the `protobuf-java` version in
the POM of `io.camunda:camunda-client-java`. The 8.8 and the 8.9 line need nothing, because both platforms
already manage a protobuf newer than their clients ask for.

### The 8.9 line on Spring Boot 4.0

On `2.x.y-8.9` with Spring Boot 4.0 your application pins Apache HttpClient 5 itself, before it imports the Spring
Boot BOM:

```xml
<dependency>
  <groupId>org.apache.httpcomponents.client5</groupId>
  <artifactId>httpclient5</artifactId>
  <version>5.6.5</version>
</dependency>
<dependency>
  <groupId>org.apache.httpcomponents.core5</groupId>
  <artifactId>httpcore5</artifactId>
  <version>5.4.4</version>
</dependency>
<dependency>
  <groupId>org.apache.httpcomponents.core5</groupId>
  <artifactId>httpcore5-h2</artifactId>
  <version>5.4.4</version>
</dependency>
```

With `spring-boot-starter-parent` as your parent, set the properties `httpclient5.version` and `httpcore5.version`
instead.

The Camunda client talks REST through this HTTP client. The 8.9 client calls a method which came with
`httpclient5` 5.6, and Spring Boot 4.0 manages 5.5. Without the pin your application does not start. The adapter
stops the boot while it builds its client, with a message that names the versions on your classpath and the
entries to add.

Read the numbers from the client of your line rather than from here:

```bash
mvn dependency:tree -Dverbose -Dincludes=org.apache.httpcomponents.client5,org.apache.httpcomponents.core5
```

Spring Boot 4.1 and Quarkus 3.40 manage 5.6 already. The 8.8 and the 8.10 line ask for 5.6 as well, but they run on
5.5, so they need nothing on Spring Boot 4.0.

### Moving to another line

Moving to the next line means upgrading the cluster, so it is one decision rather than two. Renovate will not
make it for you. Extend the preset shipped with the adapter, and Renovate reads the suffix as a compatibility
value, which it never changes on its own.

```json
{
  "extends": ["github>camunda-community-hub/vanillabp-camunda8-adapter//renovate/camunda8-lines.json"]
}
```

All three lines take bugfixes. 8.10 is where new features land, and 8.8 and 8.9 take fixes for as long as they
are carried.

A line is carried as long as Camunda keeps its minor in standard maintenance. It ends on that date, not
earlier [(why)](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#60-a-bugfix-line-ends-when-camunda-stops-maintaining-its-minor-and-not-before).
The date is Camunda's own, published per minor in its
[release policy](https://docs.camunda.io/docs/reference/announcements-release-notes/release-policy/), so while
Camunda still fixes your cluster this adapter still gets fixes for it:

| Line | Carried until |
|---|---|
| 8.8 | 13 April 2027 |
| 8.9 | 12 October 2027 |
| 8.10 | 11 April 2028 |

So a line does not end on the day the next minor goes GA (general availability). Ending it then would ask a
cluster which is still in support to upgrade before it can have the next fix. Camunda maintains a minor for 18 months and
releases one every six months, so three of its minors are in maintenance at any moment.

Your line gets its last release before its date. After that nothing new is published for it. What was published
stays in the registry, so a build which pins it keeps resolving. The date is the one to plan your
cluster upgrade against.

Which lines exist is a different question. A minor Camunda maintains does not have to have a line here, so read
the table under [which release line to use](#which-release-line-to-use) for the lines there are today.

There is no preview line at the moment. A preview line exists while Camunda publishes pre-releases of the next
minor. It makes a feature which only the new cluster has available before that cluster is GA. It is published as
a pre-release itself (`2.x.y-8.11-alpha1`). Take it only where the cluster is not in production yet.

Snapshots carry the line as well: `2.0.0-8.8-SNAPSHOT`, `2.0.0-8.9-SNAPSHOT` and `2.0.0-8.10-SNAPSHOT`. So you
can try your line before it is released. They are in the GitHub Packages registry of this repository,
`https://maven.pkg.github.com/camunda-community-hub/vanillabp-camunda8-adapter`, which needs a token with
`read:packages` even for reading.

## The Camunda client

The adapter uses the plain Java client `io.camunda:camunda-client-java`, **not** Camunda's Spring SDK / Spring
Zeebe: VanillaBP does the platform wiring and configuration itself, so a client carrying its own platform
integration would conflict with it. (The deprecated `io.camunda:zeebe-client-java` is avoided on purpose.)

On every release line, the adapter supplies the threads the client runs on, not the client itself. The adapter
hands the client an executor which keeps two things apart: the handlers, which run as many at once as there are
execution slots, and the timing of the polls, which no handler can occupy. Two things follow, and both are worth
knowing before you tune anything. A blocked handler never stops the adapter from asking the cluster for work. On
the 8.8 line it used to, because that client gives one executor both roles. And a worker asks for work only while
a slot is free, so a job is never fetched into a queue where its lock would run out while it waits.

The [configuration page](Configuration#how-many-handlers-run-at-once) says how many slots there are, what a
blocked one costs and where the rule reaches its limits. Why it is built this way is
[decision 18](https://github.com/camunda-community-hub/vanillabp-camunda8-adapter/blob/main/DECISIONS.md#18-the-adapter-supplies-the-executor-and-a-worker-asks-for-work-only-while-a-slot-is-free).

The bean belongs to the adapter, although your application can inject it. Use it to look at the cluster if you
have to, and not to send commands. Every command your code sends through it ties the application to the Camunda
API. Then the move to another BPMS, which is a Maven profile in VanillaBP, becomes a rebuild. A task list is where this
comes up first, because completing a user task straight on the cluster looks like the short way. It is also where
it hurts first: while VanillaBP asks whether a user task is still open, the cluster refuses every command against
that task, see [asking about open user tasks](Configuration#asking-about-open-user-tasks).
