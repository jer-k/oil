# D25 · Rebuild conversation and run state from committed events

**Agreed direction on 2026-12-31** · [Architecture](../architecture.md) · [Q08 and Q104](../questions.md#before-choosing-an-execution-model) · [Q44](../questions.md#storage)

Use the ordered, durable events in the [primary store](storage.md) as the source of truth for recovery. This is event sourcing for Oil’s execution state. Start without a separate checkpoint. The same [history](run-history.md) also supports later eval exports.

## One history, two views

A parent asks Fridgedoor to add milk and check the soccer schedule. Oil saves the [Code Mode program](code-mode.md), its two tool requests, a grocery receipt, a failed calendar attempt and a retry scheduled for 6:10 pm.

- **Conversation.** The parent’s request and the model’s Code Mode call are in the conversation. The program still owes a result. Its saved grocery receipt can be reused internally.
- **Run state.** The grocery step is complete. The calendar step has used one attempt and must wait until 6:10 pm. A timeout handled internally need never appear as a message to the model.

After [context compaction](run-history.md#compaction-in-the-event-history), use the saved compaction result to rebuild model context and the underlying execution events to recover pending work.

Rebuilding these views only reads saved facts. It makes no model calls, sends no requests and schedules no timers. At 6:07 pm the host can use the rebuilt state to arrange a wakeup. When due, the loop [rechecks permissions, cancellation and limits](suspension-and-resumption.md) before retrying the calendar lookup.

[Subscriber notifications](event-durability.md) can be missed. Ephemeral progress can disappear. Neither is needed to recover. If a write was attempted but its outcome was never saved, the rebuilt state must preserve that [uncertainty](../explorations/lost-receipt.md).

## What we explored

Source review on 2026-12-31. No recovery test has run.

- [The recovery comparison](../explorations/recovery-strategies.md) considered an authoritative checkpoint alongside history. It would give fast restarts but require keeping both representations consistent. Oil already needs the history for evals. If rebuilding long threads becomes expensive, try a disposable snapshot and verify that deleting it leaves recovery unchanged.
- [Microsoft’s event sourcing guide](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) describes deriving state from ordered events. Oil will need to interpret older records and test that each transition leaves enough evidence. Re-executing the original loop code against past responses is a separate design.
- [Blood’s SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) could commit related facts together. Oil still needs to define ordering, identities and the [commit boundaries](../questions.md#before-choosing-an-execution-model).
