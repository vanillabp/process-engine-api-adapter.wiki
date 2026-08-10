# Transactional behavior

## ExecutionMode and VanillaBP's two-phase start

Since version 1.6 every Process-Engine-API command carries an
[`ExecutionMode`](https://github.com/bpm-crafters/process-engine-api/issues/281)
(`dev.bpmcrafters.processengineapi.ExecutionMode`): `DEFAULT`, `ASYNC`, `SYNC`, `PREFLIGHT_CHECK`. This maps
directly onto VanillaBP's two-phase workflow start:

| VanillaBP | ExecutionMode | Meaning |
|---|---|---|
| phase one (inside your transaction) | `PREFLIGHT_CHECK` | validate only, no execution |
| phase two (after your commit, via the outbox) | `SYNC` | execute |

Accordingly the adapter treats the Process-Engine-API as a **remote BPMS**:
`needsTwoPhaseCommitForStartingWorkflows()` returns `true`, so all workflow starts run through VanillaBP's generic
[transaction-outbox](https://github.com/vanillabp/adapter-platform-integration/wiki/Spring-Boot-integration#configure-the-transaction-outbox)
path.

## Starting a workflow

- **Phase one** maps to `ExecutionMode.PREFLIGHT_CHECK`: validate only, inside your transaction.
- **Phase two** maps to `ExecutionMode.SYNC`, so the instance is created after your commit.

The aggregate id travels as a **process variable** named after the aggregate's ID property
(`AggregatePersistenceAware.getAggregateIdName()`), because the Process-Engine-API has no business-key slot
([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 3).

Phase two is **at-least-once**, so duplicate starts are possible until the core-side workflow-instance registry
lands. Do not build on exactly-once semantics.

## Completing tasks and correlating messages

The same two-phase shape applies to task and user-task completions: `PREFLIGHT_CHECK` in phase one, `SYNC` after
your commit, see [Workflow tasks](Workflow-tasks) for the details. Message correlation **cannot** carry an execution mode
(the command classes are `final`), see [Message correlation](Message-correlation).

`@WorkflowTask` handlers commit their local transaction BEFORE the completion command is sent, which is why
deliveries are at-least-once and handlers have to be idempotent.

## Awareness probes (BPMS election)

| Probe | Mechanism | Notes |
|---|---|---|
| task / user task | `PREFLIGHT_CHECK` completion | untyped failures: a failing probe cannot be told apart from an unreachable engine and maps to "unknown" ([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 10) |
| workflow | *not possible* | answers optimistically with a one-time guiding WARN ([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 11) |

Both limitations only matter when several BPMS are configured side by side
([BPMS migration](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration)).
