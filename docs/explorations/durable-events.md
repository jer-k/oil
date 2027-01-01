# Which facts belong in Oil’s durable history?

Exploration on 2026-12-31 · [Q04](../questions.md#what-can-oil-promise) · [Q11](../questions.md#before-choosing-an-execution-model) · [Q77](../questions.md#events)

[D12](../decisions/event-durability.md) says when Oil can announce a durable event. [D25](../decisions/event-recovery.md) makes the committed history authoritative. [D26](../decisions/durable-facts.md) settles the three principles. The example event names remain illustrative.

## Try removing one fact

Imagine restarting with only the remaining history. Could Oil take the wrong action, lose something it accepted, or fail to reconstruct what the model saw for a [later eval](../decisions/run-history.md)? If so, preserve the fact. Give it its own event when it can happen independently. If it follows unambiguously from other records, derive it.

A durable event records something Oil knows happened. It can be as modest as “Oil accepted a cancellation request.” That is enough to stop new attempts. It says nothing about whether an in-flight write stopped.

## One grocery write

A parent asks to add milk. The model requests a write. Assume both permission checks pass and no confirmation is needed. These names illustrate a possible history. Each row identifies a point where the process could stop.

| Last fact committed | Evidence available after restart | What the loop can do |
| --- | --- | --- |
| Run accepted | Original input, requester reference and applicable limits | Prepare the first model request. |
| Inference attempt prepared | Step and attempt IDs, model, settings and assembled input or stable references to it | The provider may have received the request. Apply retry and budget rules if there is no saved response. |
| Model response saved | The response requests adding milk, with call ID and proposed arguments | Check permissions. No tool attempt has been prepared yet. |
| Tool attempt prepared | Tool and call ID, attempt number, final authorized arguments, stable operation key if supported and retry policy | The write may have happened. [Reconcile the outcome](lost-receipt.md) or retry only when safe. |
| Tool result saved | Matching call ID, receipt and result supplied to the loop | Reuse the result. Prepare the next inference without adding milk again. |
| Final response and run completion saved | The answer and terminal outcome | Return the answer without new model work. |

The second inference follows the same preparation rule as the first. A committed intent must precede dispatch. If that commit fails, do not call the dependency. Keep the external call outside the local transaction. Commit an outcome before relying on it for subsequent work. Only then notify observers.

**Why separate the model response from the tool attempt?** A model can request an action that the application denies. It can also propose arguments that validation changes. The original response already proves the request. Preserve a denial, approval wait or prepared attempt separately because each tells us something new.

## Other boundaries to test

- **Controls.** Preserve accepted steering, queued input, cancellation, approval requests and decisions. Keep enough identity to tell which work each decision covers and when input was consumed. A request for approval and its resolution can be days apart.
- **Retries and limits.** Keep failed attempts even when the next one succeeds. Record what budget was spent or remains unknown. When a timeout leads to a scheduled retry, try committing the failure and absolute retry time together. A timeout alone cannot establish whether a write took effect.
- **Compaction.** Save the [replacement content and covered entries](../decisions/run-history.md#compaction-in-the-event-history) when the replacement takes effect. A summary can change the next inference while leaving pending work unchanged.
- **Derived state.** The number of unresolved calls can be computed from the response and their outcomes. A separate “turn complete” event earns its place only if it adds a fact the existing records cannot supply.
- **Ephemeral progress.** Token deltas, a progress percentage and span updates can disappear when the final committed result carries everything needed. If a partial answer becomes part of a later model input, preserve the content that was used.

## What we explored

Source review on 2026-12-31. No Oil implementation or crash test has run.

- [Pi Durable’s tool handler](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/tool.ts#L210-L235) validates arguments and commits intent before execution. Its [interruption path](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/tool.ts#L270-L302) checks both the recorded and current replay policy before rerunning a tool.
- [Temporal’s event history](https://docs.temporal.io/encyclopedia/event-history) distinguishes requested actions from recorded facts. Its [retry history](https://docs.temporal.io/encyclopedia/retry-policies#event-history) avoids filling workflow history with individual activity starts. Oil has an extra reason to keep attempts visible to the loop. A [fault injection trial](../decisions/eval-harness.md) may need to show that a retry hid a failure. Provider-internal retries may need separate instrumentation.
- [Blood’s SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) can commit related local records together. Oil owns the decision about which facts belong in each commit. A local transaction cannot guarantee a receipt from a remote service.

## A small test for later

Stop the same scripted run before preparing the write, immediately after committing intent, after the service accepts the write but before saving the receipt, and after saving the receipt. Rebuild with no subscribers. The middle two histories should be indistinguishable to Oil even though the synthetic service observed different numbers of writes. Verify reconstruction itself makes no calls. Then check the behavior of safe and unsafe tools separately.
