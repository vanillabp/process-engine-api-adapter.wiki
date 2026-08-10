How this adapter serves VanillaBP's [viewing API](https://github.com/vanillabp/adapter-platform-integration/wiki/Viewing-workflows)
(`getProcessDefinitions`, `getBpmnXml`, `getWorkflowHistory`).

## What the Process-Engine-API offers, and what it does not

The bpm-crafters Process-Engine-API has **neither a repository nor a query/history API**: deployed processes
cannot be read back, and there is no way to ask for a workflow's timeline. The adapter therefore answers from
what **this application version deployed**, since VanillaBP reads every workflow module's BPMN at each boot:

| Part of the API | This adapter |
|-----------------|--------------|
| `getProcessDefinitions` | the deployed process, versioned by the **deployment key** (the API's only version information; it identifies a deployed BUNDLE, not a process version) |
| `getBpmnXml` | the deployed BPMN resource, byte for byte |
| `getWorkflowHistory` | the definition plus start/end time `null` and an element history of `null`, the SPI's documented "not supported by the underlying BPMS" |

Consequences:

- **No element history**, therefore also **no secondary history contexts**: call activities cannot be drilled into
  (a viewer can still render the top-level diagram).
- **No call-activity definitions**: the Process-Engine-API has no BPMN model type and no notion of call activities,
  so which sub-process a call activity addresses is not resolvable in a BPMS-agnostic way. `usedByElements` is
  therefore never filled.
- A workflow running on a definition deployed by a **previous application version** is served with the currently
  deployed model, because the API offers nothing to resolve older versions.

These limitations are recorded in the adapter's `GAPS.md` (the mock-first gap list) and would be resolved by
extending the Process-Engine-API with a repository/query API.
