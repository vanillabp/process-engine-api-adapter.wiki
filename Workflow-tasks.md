# Workflow tasks on the Process-Engine-API

The generic contract of a `@WorkflowTask` method (aggregate loaded, method invoked, aggregate saved; `TaskException`
= BPMN error with committed changes; any other exception = rollback and retry) is described in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks). This page adds
what the Process-Engine-API does with it.

## Wiring in the BPMN

The Process-Engine-API itself does not define the mapping, so the adapter adopts the **Camunda 8 convention**: the
task definition is the `zeebe:taskDefinition` type of the service task (also send, business-rule and script
tasks), see [`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 7.

Task wiring is validated at deployment: every BPMN task needs a matching `@WorkflowTask` method, and unwired
`@WorkflowTask` methods are reported per module.

## Delivery and execution model

When workflow processing starts, the adapter opens ONE `TaskSubscriptionApi` subscription per distinct task
definition of the module's BPMN files. Deliveries may arrive **at least once** depending on the underlying engine,
so write handlers idempotently.

A delivered task runs the `@WorkflowTask` method in a NEW local transaction which **commits BEFORE** the
completion command is sent (the at-least-once ordering). Outcomes:

- normal return → `completeTask`;
- `TaskException` → `completeTaskByError` with the error code (the aggregate changes stay COMMITTED, as in
  Version 1);
- `@TaskId` handlers leave the task open for asynchronous completion;
- any other exception → local rollback plus `failTask`, and the retry semantics are the underlying engine's.

A completion failing AFTER the local commit is tolerated with a WARN: the engine redelivers and the idempotent
handler converges.

All completion commands carry **`ExecutionMode.SYNC`**: they run after the local commit, which is the phase-two
shape (see [Transactional behavior](Transactional-behavior)). The API's built-in command classes cannot carry a
non-default mode, so the adapter subclasses them
([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 8).

## Routing a delivered task to its BPMN process

The adapter expects the engine to supply the BPMN process ID as the task meta entry **`bpmnProcessId`**
([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 6). Without that
meta entry a task definition used by several processes of one workflow module cannot be routed, which a guiding
error explains. The task definition then has to be unique across the module's processes.

With the [name-clash-avoidance mode](Configuration#keeping-workflow-modules-apart) `use-prefix` the adapter
subscribes to PREFIXED task definitions (`<workflow module>__<bpmn process>__<task definition>`), which makes them
unique across modules and processes by construction, so the routing above no longer depends on the
`bpmnProcessId` meta entry (unless you switch the per-process part off with
`prefix-task-definitions-per-process: false`). Your BPMN and your `@WorkflowTask` methods keep the plain task
definitions, and the translation happens at the boundary.

## Asynchronous tasks (`@TaskId`)

`ProcessService#completeTask` / `#cancelTask`:

- the awareness probe and the phase-one existence check are `ExecutionMode.PREFLIGHT_CHECK` completions, which
  validate only, exactly what the mode is for;
- the actual completion runs after your commit, through the outbox, as a SYNC `completeTask` respectively
  `completeTaskByError` (a task which is already gone is tolerated, the at-least-once residual).

**Limitation:** Process-Engine-API failures are untyped, so a failing probe cannot be told apart from an
unreachable engine and maps to "unknown"
([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 10). This matters in
multi-BPMS [migration setups](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration).

**`@TaskEvent CANCELED` cannot be delivered:** the subscription's termination callback carries only the task ID,
no aggregate reference.

## User tasks

User tasks with a `zeebe:formDefinition` **EXTERNAL reference**, which is their task definition, are subscribed
via the Task Subscription API with `TaskType.USER`.

- A delivered user task is a `CREATED` notification to an OPTIONAL `@WorkflowTask` method. It never completes the
  task, and the task's ID arrives via `@TaskId`.
- `CANCELED` cannot be delivered (same termination-callback gap as above).
- `completeUserTask` / `cancelUserTask` run through the `UserTaskCompletionApi` with the same
  `PREFLIGHT_CHECK` (phase one) / `SYNC` (phase two) mapping as service tasks.
- A failing notification is logged loudly but never breaks the user task itself.

## Versions of a process

The Process-Engine-API knows no version of a deployed process definition: `TaskInformation` carries a free-form
`meta` map, `DeploymentInformation` reports a deployment key and time, and no API answers which versions of a process
exist. The adapter therefore reports the version tag from the task's meta map (key `processDefinitionVersionTag`,
named by the API's `CommonRestrictions`) where the engine behind the API supplies it, and nothing else.

What that means for
[`@WorkflowTask(version = ...)`](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#versions-of-a-process):
an exact tag (`version = "release-2024"`) works where the engine supplies it, and anything which has to be placed in
the deployment order - a version number, a range, `>` or `<` - matches nothing and is reported once with a guiding
message. Methods without the attribute serve every version, as everywhere else. See `GAPS.md` entry 19 in the
adapter's repository for what the API would have to offer.

## Sharing workflow-aggregate data

The Process-Engine-API is treated as a **remote** BPMS: the engine can only evaluate what the payload carries. The default of this adapter is therefore **everything is shared**, unless you exclude it with `@NoSyncWithBPMS` (see [workflow aggregates](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-aggregates#fine-grained-control-over-attributes-synchronized-to-the-bpms)).

The shared attributes travel as the payload of every command the adapter sends on behalf of a workflow: the start commands (both the preflight check of phase one and the actual start of phase two), **the completion of a task at the end of a `@WorkflowTask` method** (`completeTaskByError` for a `TaskException` included), completing or canceling an asynchronous task, completing a user task and correlating a message. Independent of the annotations, the **workflow aggregate's ID is always part of the payload**, named after the aggregate's ID attribute: the API has no business-key slot, so that value is how VanillaBP finds the workflow again.

The payload of the completion at the end of a `@WorkflowTask` is what makes a **gateway directly behind that task** work: it evaluates the values the method produced. The aggregate is read AFTER the method's local transaction committed, in an own transaction. If that read fails, the task is still completed, with the aggregate-ID variable only and a warning naming the workflow.

Message correlation follows the same rule: no message CONTENT travels, only the aggregate state.

