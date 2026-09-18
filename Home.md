## VanillaBP adapter for the bpm-crafters Process-Engine-API

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to the BPMS-agnostic
[bpm-crafters Process-Engine-API](https://github.com/bpm-crafters/process-engine-api), a second vendor-neutral
API besides VanillaBP, but at a lower level: command/API-oriented rather than aspect-oriented. Building a
VanillaBP adapter on top of it lets a single adapter target **every BPMS the Process-Engine-API supports**.

> **Experimental, mock-first.** The adapter is developed against an in-memory fake of the Process-Engine-API to
> discover, feature by feature, where either VanillaBP or the Process-Engine-API needs an extension. Those
> findings are collected in
> [`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), and the
> [Deviations](Deviations) page links its entries.

Everything not specific to this adapter (workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
migration, Spring Boot / Quarkus setup) is documented in the
**[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)**. Read that first. This wiki
only adds what a user of THIS adapter has to know:

1. [Getting started](#getting-started)<br>
   The dependencies per platform, and the smallest configuration which runs.
1. [Configuration](Configuration)<br>
   The adapter's keys, how to plug in a real engine and what your BPMN model has to look like.
1. [What becomes of a shared value](What-becomes-of-a-shared-value)<br>
   Why this is the one adapter which cannot tell you what an engine stores, and what to measure instead.
1. [Deviations](Deviations)<br>
   Where this adapter does not deliver what VanillaBP promises, which is a longer list than elsewhere.
1. [Why an adapter against the Process-Engine-API?](#why-an-adapter-against-the-process-engine-api)<br>
   What this adapter is for, and why it is built against a fake first.

## Getting started

### Spring Boot

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>process-engine-api-adapter-spring-boot</artifactId>
  <version>2.0.0</version>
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
  <groupId>io.vanillabp</groupId>
  <artifactId>process-engine-api-adapter-quarkus</artifactId>
  <version>2.0.0</version>
</dependency>
```

### Minimal configuration

The adapter provides the VanillaBP adapter *type* `process-engine-api`. Your workflow modules are found by their
descriptors and their BPMN is read from the
[conventional location](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#where-vanillabp-looks-for-bpmn-files)
`classpath*:<workflow-module-id>/processes/process-engine-api`. Two things have to be said explicitly:

```yaml
vanillabp:
  prioritized-adapters:
    - pea
  adapters:
    pea:
      type: process-engine-api
      name-clash-avoidance: use-prefix   # or 'none' - this adapter has no default
```

**You have to choose a name-clash-avoidance mode**, because the Process-Engine-API offers no isolation of its own
and VanillaBP's default `by-adapter` cannot be served, see [Deviations](Deviations#workflow-modules-cannot-be-kept-apart-by-the-engine).
The adapter id may be dropped from the example above when you keep the id `process-engine-api`, which is the type
and therefore needs neither `type` nor the priority list.

By default it runs against the **in-memory mock engine** shipped with the adapter. Provide your own beans of the
Process-Engine-API interfaces to run against a real implementation, see [Configuration](Configuration#which-engine-does-it-talk-to).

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
