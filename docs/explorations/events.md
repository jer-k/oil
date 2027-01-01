# What should an observer of the loop see?

Exploration from 2026-12-30 · [Q51 and Q76–Q80](../questions.md#events) · Source and test review only. See [D11](../decisions/events.md) for the agreed responsibilities and [D12](../decisions/event-durability.md) for the commit rule. Subscriber delivery remains open.

A parent asks, “What can we make before soccer?” The phone disconnects while the agent checks the calendar. When it reconnects, does it need every update it missed, or just the latest conversation and the work still in progress? An eval investigating a second calendar lookup might need both attempts even though the phone only needs one answer.

## What we explored

### Pi exposes the steps of the loop

[Pi's event types](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/types.ts#L535-L558) group events around a run, a turn, a message and a tool execution. One prompt can take two turns. A simplified [loop trace](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L248-L305) for the dinner question, omitting the input message and optional updates, would look like this.

```text
agent_start
  turn_start
    message_start → message_update … → message_end   assistant requests calendar
    tool_execution_start → tool_execution_end       calendar lookup
    message_start → message_end                     tool result
  turn_end
  turn_start
    message_start → message_update … → message_end   dinner suggestion
  turn_end
agent_end
```

Three details affect what an observer can infer.

- [Agent.subscribe](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent.ts#L270-L283) awaits listeners in order. A slow subscriber can delay the run. This is useful for coordination but expensive if a phone or analytics service is slow.
- [Tool execution start](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L551-L568) precedes [argument validation and the hook that can block a call](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L734-L763). A child could request a chore deletion and trigger a start event even though the handler never runs. An eval should check handler invocation and the resulting chore as well.
- [Parallel tools](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L632-L654) can finish out of order. Pi emits execution endings as calls finish, then emits their result messages in request order. Counting both as executions would double the count.

### Cloudflare Agents has several audiences

| Surface | What it tells the observer |
| --- | --- |
| [Agent state](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/index.ts#L1652-L1697) | After persistence the SDK broadcasts state to eligible connections, then runs the state-change hook separately. The hook can fail without undoing the update. |
| [Lifecycle capabilities](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/lifecycle/capability.ts#L30-L34) | Emit best-effort diagnostics. For example, [PiHarness reports a wake error](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/pi/harness.ts#L912-L916). A [failed sink](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/lifecycle/durable-object-lifecycle.ts#L1031-L1064) is logged. |
| [ThinkHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/events.ts#L18-L55) | Distinguishes an in-flight chunk, an interrupted attempt and a persisted message. [Listeners](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/events.ts#L103-L146) can follow one session or all sessions. |
| [PiHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/pi/harness.ts#L1206-L1220) | Delegates to Pi Durable. A watch starts with recent entries and live progress, then sends changes. The application can render the current answer and running tools immediately. |

### Two ways to reconnect

[Cloudflare's AI Chat package](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/tests/resumable-streaming.test.ts#L263-L298) tests batching stream chunks in storage. Its [WebSocket transport test](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/tests/ws-transport-resume.test.ts#L256-L299) checks that replayed chunks already applied to a continuation do not display twice. This approach preserves the stream for a client that expects chunks.

[Pi Durable's watch](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L588-L630) starts from a current view. A client can fill transcript gaps separately. [Slow observers can receive merged changes](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L636-L638). Partial text and tool progress can reach watchers before the storage flush, so a process crash can lose recent progress even if a connected client saw it. Cloudflare's [experimental channel interface](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/experimental/channels/harness.ts#L135-L175) also describes resuming from state, including a partial answer.

## Implications for Oil

Blood's community [agent-toolkit](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood#L23-L36) defines an injectable event service and a recording interface for inspection. Its [loop](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/loop.blood#L9-L16) propagates emission failures. Oil could use a recording layer for evals and report a failed recording separately from the outcome of the run.

One candidate is to expose typed loop events for observers and let a UI watch a current conversation view built from the [primary store](../decisions/storage.md) plus live progress. A pending approval would remain discoverable after a restart even if no client heard the notification. [Permission checks](../decisions/permissions.md) would still run in the dispatch path. An alternative is to give clients an ordered stream they can resume from a saved position. That requires deciding what to retain, how to handle gaps and how to suppress duplicates.

## A small comparison to try later

Script a calendar lookup and disconnect the phone after the first few words of the answer. In one trial, let the agent finish. In another, kill the process before the partial answer is saved. In a third, disconnect after saving a pending approval but before notifying anyone. Compare what the phone can reconstruct, what the eval recorded and how many times the tool actually ran. Repeat with a slow observer. No experiment has run yet.
