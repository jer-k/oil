# D26 · Persist intent and outcomes, derive state

**Agreed on 2026-12-31** · [Architecture](../architecture.md) · [Q04](../questions.md#what-can-oil-promise) · [Q11](../questions.md#before-choosing-an-execution-model) · [Q77](../questions.md#events)

1. Preserve the facts needed to [recover](event-recovery.md) and [export an eval later](run-history.md), including what the model saw.
2. Commit intent before dispatching an external operation, including inference and tool calls. Record the observed outcome afterward. If Oil cannot confirm the intent commit, hold dispatch until it can.
3. Derive state whenever the committed facts determine it unambiguously. For example, the calls a [Code Mode script](code-mode.md) has issued and their outcomes tell us which calls remain outstanding.

A request to add milk can be denied. A script reaching the host with that call proves the request. A branch in generated source alone tells us nothing about whether it ran. A prepared attempt means the handler may have run. A saved receipt establishes success. If the process dies between preparation and the receipt, preserve the [uncertain outcome](../explorations/lost-receipt.md). An intent alone cannot tell us whether the grocery service received the request.

Saving only completed operations would cost fewer writes but hide interrupted attempts. Saving every progress update would add work to the streaming path. Revisit a particular update if losing it changes the next action or prevents reproducing an input. Event names, payloads and transaction boundaries remain open.

## What we explored

Source review on 2026-12-31. No runtime test has run.

- [Pi Durable’s tool handler](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/tool.ts#L214-L226) saves validated intent before execution. Our [grocery example](../explorations/durable-events.md#one-grocery-write) identifies the evidence available after each interruption.
- [Blood’s SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) can commit related local facts together. Oil must coordinate dispatch around those commits and [notify observers afterward](event-durability.md).
