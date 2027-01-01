# D24 · Retain enough run history to export an eval later

**Agreed on 2026-12-31** · [Architecture](../architecture.md) · [Q112](../questions.md#storage) · [Q107](../questions.md#proving-it-works)

The [primary store](storage.md) keeps the execution history needed to export a retained run even when no [eval exporter](eval-exporter.md) was configured during execution. On Friday, we can choose Tuesday’s run and produce a portable file without calling Tuesday’s model or tools again.

Suppose Fridgedoor’s calendar said 6 pm on Tuesday. By Friday the game has moved to 7 pm and Oil has compacted the conversation. The export must still recover Tuesday’s model input, the tool request, its 6 pm result and the answer. References are fine if they still resolve to the original content. A new calendar lookup would change the case.

Keeping only the latest recovery state would save space, but we would have to predict which failures would make useful evals. Retaining history costs storage and can preserve sensitive household data. The exact fields, redaction and retention period remain [open](../questions.md#storage). The guarantee covers Oil’s recorded interactions. Reproducing unobserved external state is a [separate question](../explorations/run-recordings.md#what-would-a-dependency-need-to-provide).

## Compaction in the event history

When compaction changes the context for future model calls, record when it took effect, which entries it covered and the exact summary or replacement content Oil used. Keep the original events for retained runs. An eval should be able to reconstruct what the model saw on either side of that change.

For example, if a summary covers entries 1–40 and a parent corrects the game time in entry 41, [recovery](event-recovery.md) should reuse the saved summary and include the correction once. Rebuilding history should never require generating the summary again. Pending approvals, retries and receipts still come from their own events.

The [compaction strategy](../explorations/context.md#research-to-pick-up-later) remains open. See [Q71–Q72](../questions.md#recovering-and-continuing) for how to identify the covered entries and handle new input during compaction.

## What we explored

Source review on 2026-12-31. No storage or export test has run.

- [The recovery comparison](../explorations/recovery-strategies.md) shows that the latest checkpoint can tell us what remains while omitting earlier attempts. [D25](event-recovery.md) uses that history for recovery too.
- [Blood’s SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) could commit history and progress together. Oil must define which records survive completion and compaction.
- [The calendar test](../explorations/run-recordings.md#a-first-check-for-later) checks that the export stands alone. Revisit what we retain if the test needs a live service or original database to recover the 6 pm result.
