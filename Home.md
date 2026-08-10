## VanillaBP adapter for the bpm-crafters Process-Engine-API

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to the BPMS-agnostic
[bpm-crafters Process-Engine-API](https://github.com/bpm-crafters/process-engine-api), a second vendor-neutral
API besides VanillaBP, but at a lower level: command/API-oriented rather than aspect-oriented. Building a
VanillaBP adapter on top of it lets a single adapter target **every BPMS the Process-Engine-API supports**.

> **Experimental, mock-first.** The adapter is developed against an in-memory fake of the Process-Engine-API to
> discover, feature by feature, where either VanillaBP or the Process-Engine-API needs an extension. Those
> findings are collected in
> [`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), and the limitations
> documented in this wiki reference its entries.

Everything not specific to this adapter (workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
migration, Spring Boot / Quarkus setup) is documented in the
**[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)**. Read that first. This wiki
only adds what is Process-Engine-API specific.

### Contents

1. [Getting started](#getting-started)
1. [Configuration](Configuration) — the adapter's keys and how to plug in a real engine
1. [Workflow tasks](Workflow-tasks) — task subscriptions, execution modes, retries, user tasks
1. [Message correlation](Message-correlation) — correlation API and its limitations
1. [Transactional behavior](Transactional-behavior) — `ExecutionMode` and VanillaBP's two-phase start
1. [Viewing workflows](Viewing-workflows) — what the API can serve without a repository/history API
1. [Modelling BPMN](#modelling-bpmn)

## Getting started

### Spring Boot

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>process-engine-api-adapter-spring-boot</artifactId>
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
  <groupId>io.vanillabp</groupId>
  <artifactId>process-engine-api-adapter-quarkus</artifactId>
  <version>2.0.0-SNAPSHOT</version>
</dependency>
```

### Minimal configuration

The adapter provides the VanillaBP adapter *type* `process-engine-api`. If it is the only BPMS of your
application, **adding the dependency is the configuration**: no `vanillabp.*` property at all. The adapter is
derived from the classpath (its id is the type `process-engine-api`), your workflow modules are found by their
descriptors and their BPMN is read from the
[conventional location](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#where-vanillabp-looks-for-bpmn-files)
`classpath*:<workflow-module-id>/processes/process-engine-api`.

Give the adapter instance a **custom id** whenever you prefer another name. A custom id can never be derived, so
it needs its type and the priority list:

```yaml
vanillabp:
  prioritized-adapters:
    - pea
  adapters:
    pea:
      type: process-engine-api
      name-clash-avoidance: use-prefix # or 'none' - this adapter has no default
```

**You have to choose a name-clash-avoidance mode.** The Process-Engine-API offers no isolation of its own (no
tenants, no scopes), so VanillaBP's default `by-adapter` cannot be served and the boot fails with a message naming
the alternatives: `use-prefix` (the adapter prefixes the identifiers with the workflow module id) or `none` (your
identifiers are unique across modules already). See [Configuration](Configuration#keeping-workflow-modules-apart).

**Only ONE adapter id of this type is possible.** The Process-Engine-API implementation is provided by your
application as beans and carries no per-adapter-id connection configuration, so two ids would talk to the very
same engine. VanillaBP fails the boot with a guiding message. A migration between two engines behind the
Process-Engine-API is therefore not expressible (see the adapter's `GAPS.md`).

By default it runs against the **in-memory mock engine** shipped with the adapter. Provide your own beans of the
Process-Engine-API interfaces to run against a real implementation, see [Configuration](Configuration).

The Process-Engine-API is treated as a **remote BPMS**, so the application also needs a phase-two outbox. It works
out of the box on JPA / JDBC and MongoDB setups, see
[Configure the transaction outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).

## Why an adapter against the Process-Engine-API?

Where a feature cannot be expressed through the Process-Engine-API, the gap is documented in
[`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md) and a BPMS-specific adapter
can fill it. This adapter uses **only the pure Process-Engine-API artifact** and none of the existing
Process-Engine-API platform implementations or adapters, whose platform-binding and configuration philosophy
differs from VanillaBP's. The Process-Engine-API is Kotlin but 100% Java-compatible, and the adapter is pure Java
(the Kotlin standard library arrives transitively).

## Modelling BPMN

The Process-Engine-API does not define how a BPMN task names its implementation, so this adapter adopts the
**Camunda 8 convention**: the `zeebe:taskDefinition` type of a task is its task definition, and a user task's
EXTERNAL form reference is its task definition (see
[`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 7). Model with the
[Camunda Modeler](https://camunda.com/download/modeler/) (Camunda 8 / *Cloud* diagrams). The BPMN reference of
your underlying engine defines which elements it actually executes. See [Workflow tasks](Workflow-tasks) for the
details.

Like on every VanillaBP adapter the workflow aggregate, not process variables, is the source of truth:
VanillaBP sets only the aggregate's ID variable, and no message payload ever travels to the engine.
