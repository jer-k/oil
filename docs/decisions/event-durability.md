# D12 · Emit durable events only after commit

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q51](../questions.md#events) · [Events, Storage and Watch](events.md)

Oil derives durable events from state transitions committed to the [primary store](storage.md). The loop can emit ephemeral progress immediately. A crash can erase that progress.

| Kind | Examples | What an observer can infer |
| --- | --- | --- |
| Durable | `run_started`, `tool_requested`, `tool_completed`, `approval_requested`, `message_completed`, `run_completed` | The primary store has committed the corresponding state. Recovery can read it. |
| Ephemeral | `message_delta`, `tool_execution_progress` | The loop reported progress. Some or all of it may disappear on restart. |

The names illustrate the rule. The [durable event exploration](../explorations/durable-events.md) asks which facts need their own records. The exact event types and payloads remain open.

## A calendar lookup across a crash

When the calendar tool returns “Soccer starts at 6 pm,” Oil saves the result with the call ID. Only after the commit succeeds may it emit `tool_completed`.

- If the commit fails or its outcome is unknown, withhold `tool_completed` until Oil can confirm the result is durable.
- If Oil crashes after the commit but before notifying subscribers, recovery can read the result even though a subscriber missed the event. A missing notification alone is no reason to rerun the tool.

Durability covers the saved state. [D25](event-recovery.md) uses the committed history for recovery. [Subscriber delivery and replay](../questions.md#events) remain open. An external write can still succeed before Oil saves its receipt. See the [lost receipt](../explorations/lost-receipt.md).

## What we explored

Source review on 2026-12-30. No runtime test yet.

- [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L636-L638) lets observers see partial answers before a storage flush. Oil can keep streaming responsive while reserving completion events for recoverable results.
- [Cloudflare Agents](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/index.ts#L1652-L1697) broadcasts a persisted state change before running its notification hook. [Blood's SQL transaction support](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) gives us a commit boundary to test. Oil must decide which transitions to announce there.

Saving every delta before publishing it could support exact stream replay at the cost of more writes or delayed updates. Revisit that tradeoff if a consumer needs every intermediate update after a restart.

## A test to run later

Hold the primary commit open. A recorder may receive progress but must see no completion. Fail the commit and check again. On a successful commit, read the result by call ID as soon as the recorder sees completion. Repeat with a crash between commit and notification, then reopen the store and verify the same result is available.
