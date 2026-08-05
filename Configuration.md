# Configuration

The adapter is configured at VanillaBP's canonical per-adapter location `vanillabp.adapters.<id>.*` (see
[Configure the adapters](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-adapters)):

```yaml
vanillabp:
  prioritized-adapters:
    - pea
  adapters:
    pea:
      type: process-engine-api
```

| Key | Default | Description |
|---|---|---|
| `type` | the adapter id | must be `process-engine-api`; may be omitted if the adapter id already IS `process-engine-api` |

The adapter itself contributes no further configuration keys: *how* to reach a BPMS is the concern of the
Process-Engine-API implementation you plug in, and it is configured by that implementation's own means.

## Which engine does it talk to?

By default the adapter runs against the **in-memory mock engine** `io.vanillabp.pea.mock.InMemoryProcessEngine`
shipped with it — useful for tests and for exploring the adapter without any infrastructure. Provide your own
beans of the Process-Engine-API interfaces to replace it:

- **Spring Boot:** any bean of the respective interface replaces the mock.
- **Quarkus:** any non-default CDI bean of the respective interface replaces the mock (the mock is a
  `@DefaultBean`).

## Deployment

On startup each workflow module's BPMN resources are parsed (JDK StAX, one entry per
`<bpmn:process isExecutable="true">`) and deployed via the Process-Engine-API's `DeploymentApi`.

Because the API has no workflow-module / tenant namespace matching VanillaBP's, resources are deployed to the
default tenant — **module isolation relies on unique BPMN process ids across modules**
([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 4).

## Task-scoped configuration

The adapter has no task-scoped configuration keys, so VanillaBP's
[four-level configuration pattern](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#task-scoped-adapter-configuration)
does not apply here. Timeouts and retry behavior are properties of the underlying engine.
