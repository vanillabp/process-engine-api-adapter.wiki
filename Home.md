## VanillaBP adapter for the bpm-crafters Process-Engine-API

This wiki describes the Process-Engine-API adapter of VanillaBP 2.0, the current major version. There
is no version of this adapter for VanillaBP 1.

This adapter connects a [VanillaBP](https://www.vanillabp.io) business application to the
[bpm-crafters Process-Engine-API](https://github.com/bpm-crafters/process-engine-api). The Process-Engine-API
does not depend on one BPMS. Like VanillaBP, it is an API which no single vendor owns. It works at a lower
level, though: you send it commands, while VanillaBP describes your process in aspects of your business code.
An adapter built on top of it can reach **every BPMS the Process-Engine-API supports**.

> **Experimental, mock-first.** We develop the adapter against an in-memory fake of the Process-Engine-API.
> Feature by feature, this shows where VanillaBP or the Process-Engine-API needs an extension. We collect
> these findings in
> [`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), and the
> [Deviations](Deviations) page links its entries.

The **[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki)** covers everything which
is not special to this adapter: workflow modules, workflow aggregates, the `@WorkflowTask` contract, BPMS
migration and the setup on Spring Boot or Quarkus. Read it first. This wiki only adds what a user of THIS
adapter has to know:

1. [Getting started](#getting-started)<br>
   The dependencies per platform, and the smallest configuration which runs.
1. [Configuration](Configuration)<br>
   The adapter's keys, how to plug in a real engine and what your BPMN model has to look like.
1. [What becomes of a shared value](What-becomes-of-a-shared-value)<br>
   Why this is the one adapter which cannot tell you what an engine stores, and what to measure instead.
1. [Deviations](Deviations)<br>
   Where this adapter does not deliver what VanillaBP promises, which is a longer list than elsewhere.
1. [Why an adapter against the Process-Engine-API?](#why-an-adapter-against-the-process-engine-api)<br>
   What this adapter is for, and why we build it against a fake first.

## Getting started

Import the BOM of your platform (Spring Boot or Quarkus) first and then `io.vanillabp:vanillabp-bom`, as
[Taking versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Platform-integrations#taking-versions-the-platform-bom-first) in the VanillaBP wiki explains.
The adapter is not part of that BOM, so its dependency below keeps a version of its own.

### Spring Boot

```xml
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>process-engine-api-adapter-spring-boot</artifactId>
  <version>2.0.0</version>
</dependency>
```

### Quarkus

VanillaBP and the adapter are both Quarkus extensions, so you add both of them yourself:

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

The adapter brings the VanillaBP adapter *type* `process-engine-api`. VanillaBP finds your workflow modules by
their descriptors. It reads their BPMN from the
[conventional location](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-modules#where-vanillabp-looks-for-bpmn-files)
`classpath*:<workflow-module-id>/processes/process-engine-api`. Two things you have to configure yourself:

```yaml
vanillabp:
  prioritized-adapters:
    - pea
  adapters:
    pea:
      type: process-engine-api
      name-clash-avoidance: use-prefix   # or 'none' - this adapter has no default
```

**You have to choose a name-clash-avoidance mode.** The Process-Engine-API cannot keep workflow modules apart on
its own, so this adapter cannot serve VanillaBP's default `by-adapter`. See
[Deviations](Deviations#workflow-modules-cannot-be-kept-apart-by-the-engine).
You may leave out the adapter id of the example above if you use the id `process-engine-api`. That id is the
type itself, so it needs neither `type` nor the priority list.

By default the adapter runs against the **in-memory mock engine** which comes with it. To run against a real
implementation, provide your own beans of the Process-Engine-API interfaces. See
[Configuration](Configuration#which-engine-does-it-talk-to).

The adapter treats the Process-Engine-API as a **remote BPMS**, so the application also needs a phase-two outbox.
The outbox holds the calls to the BPMS until your own transaction has committed. It works out of the box with
JPA, JDBC and MongoDB, see
[Configure the transaction outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox).

## Why an adapter against the Process-Engine-API?

Some features cannot be expressed through the Process-Engine-API. We document each such gap in
[`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), and an adapter for one
particular BPMS can fill it. This adapter uses **only the plain Process-Engine-API artifact**. It uses none of the
existing platform implementations or adapters of the Process-Engine-API. They bind to a platform and take their
configuration in a different way than VanillaBP does. The Process-Engine-API is written in Kotlin but works fully
with Java. The adapter is pure Java; the Kotlin standard library comes in as a dependency of the Process-Engine-API.
