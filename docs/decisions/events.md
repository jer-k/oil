# D11 · Separate Events, Storage and Watch

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q81 and open questions](../questions.md#events)

**Subscribers are purely observational.** They can log, measure, record an eval or forward progress to a client. They have no vote on whether a tool runs or a run continues. [Permissions](permissions.md) govern dispatch. Run control owns cancellation, pauses and limits. For example, a subscriber can report token usage while the loop enforces a budget even when nobody is listening.

## Three responsibilities

| Responsibility | Question | A parent closes Fridgedoor during dinner planning |
| --- | --- | --- |
| Events | What just happened? | Subscribers can observe the agent proposing a plan and asking for approval. |
| [Storage](storage.md) | What must survive? | The primary store keeps the exact proposal and the fact that approval is pending, even with zero subscribers. |
| Watch | What is happening now? | When the parent returns, Watch shows the pending proposal and follows subsequent changes. |

[D12](event-durability.md) distinguishes committed transitions from ephemeral progress. A client missing a notification must still be able to discover pending work. Whether it should also be able to replay every missed update remains open.

## What we explored

Source review on 2026-12-30. No implementation or delivery guarantees chosen.

- [Pi awaits subscribers in order](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent.ts#L270-L283). [Cloudflare isolates failures in its lifecycle event sink](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/lifecycle/durable-object-lifecycle.ts#L1031-L1064). We still need to decide how long a slow observer can delay delivery and how an eval learns that its recording is incomplete.
- [Blood's community agent-toolkit](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood#L23-L36) separates emitting events from inspecting a recording. Oil could use a similar injectable recorder to compare a run with and without subscribers.
- [Pi Durable and Cloudflare AI Chat](../explorations/events.md#two-ways-to-reconnect) give us two reconnect strategies to compare. A current view helps a parent pick up a task. A stream of individual attempts helps an eval explain why a tool ran twice.

Letting subscribers veto actions would give applications one extension point for both policy and reporting. It would also make a missing subscriber capable of disabling a safeguard. Separate responsibilities require explicit control paths and a way to reconcile live progress with saved state. Revisit the split if a concrete use case needs a new decision inside the loop that existing controls cannot express.

## A test for the boundary

Repeat one scripted run with no subscribers, a recorder and a failing logger. Compare the tool calls, pending approval and final application state. Then reconnect a client that missed the approval request. It should find the same proposal without causing a second request. The [comparison plan](../explorations/events.md#a-small-comparison-to-try-later) covers a process crash as well.
