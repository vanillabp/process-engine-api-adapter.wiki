# Message correlation on the Process-Engine-API

The API and its rules (aggregate = source of truth, no payload travels to the BPMS, call within a transaction) are
described in the
[VanillaBP wiki](https://github.com/vanillabp/adapter-platform-integration/wiki/Message-correlation). This page
adds what the Process-Engine-API does with it.

## Mechanism

`correlateMessage(aggregate, messageName[, correlationId])` sends a `CorrelateMessageCmd` **after your commit**
(through the phase-two outbox) with

```
correlationKey = correlationId ?? aggregate ID
```

and no payload. `startWorkflowByMessage(aggregate, messageName)` sends a `StartProcessByMessageCmd` carrying only
the aggregate-ID variable.

## Limitations

Both command classes are `final`
([`GAPS.md`](https://github.com/vanillabp/process-engine-api-adapter/blob/main/GAPS.md), entry 11), with two
consequences:

1. **The execution mode cannot be transported.** There is no `PREFLIGHT_CHECK` phase one for correlation, so the
   commands travel with the DEFAULT mode.
1. **Workflow awareness cannot be probed at all.** The adapter answers optimistically, with a one-time guiding
   WARN. That is **unsafe for multi-BPMS
   [migration setups](https://github.com/vanillabp/adapter-platform-integration/wiki/BPMS-migration)**, where a
   wrong "yes" routes the operation to the wrong BPMS. Use this adapter as the only configured BPMS until the gap
   is closed.

## Idempotency

The dispatch is at-least-once (phase-two outbox). The Process-Engine-API offers no message-id deduplication, so
neither variant deduplicates engine-side. Model catch events idempotently where a duplicate correlation would
matter.
