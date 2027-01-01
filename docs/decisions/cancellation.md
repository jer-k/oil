# D14 · Make cancellation cooperative and durable

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Implementation questions](../questions.md#cancellation)

- **Cooperative.** Oil asks running work to stop. A tool may take time to respond or be unable to stop.
- **Durable.** Once Oil accepts a cancellation, the request survives a restart. Recovery must honor it even if the original process is gone.
- **The agent stays available.** Cancelling this Sunday's dinner planning leaves the household agent, its thread and next Sunday's standing instruction intact.
- **No rollback guarantee.** If the grocery service already added milk, stopping the run leaves the milk on the list. If the receipt is missing, cancellation alone tells us nothing about the outcome.

## What we explored

Source review on 2026-12-30. No runtime test yet.

[Blood's cancellation tokens](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md#L10-L26) can signal active tasks. Relying on those tokens alone would simplify the loop but lose the request when the process exits. Oil needs the [primary store](storage.md) to preserve the decision. [Pi Durable's cancellation test](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-cancellation-barrier.test.ts#L54-L107) shows why a restart test should also check whether related work advances after a stop.

The [MCP cancellation rules](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/cancellation) allow a request to finish before a stop reaches the server. Test this with the [lost receipt](../explorations/lost-receipt.md). Revisit how Oil reports cancellation if a caller cannot tell whether a write still needs reconciliation.

## Deferred until implementation

Use [the cancellation trials](../explorations/cancellation.md#a-comparison-to-try-later) to settle the API, authorization, acknowledgement timing, queue behavior, propagation and late results. The [pending approval scenario](../scenarios/pending-grocery-approval.md) remains open.
