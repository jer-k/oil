# D13 · Expose steering and follow-ups to the application

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q52 and Q82](../questions.md#run-control)

Oil exposes two ways to submit input while a run is busy. The application chooses which to use.

- **Steer** the active work. “Soccer was cancelled” changes the dinner plan the agent is preparing.
- **Queue a follow-up** for after the active work. “Check tomorrow's chores too” can wait until the dinner plan is ready.

Fridgedoor decides how a chat message maps to these controls. Another application could offer separate buttons. Steering can change a future model request. Stopping a tool already in flight is a [cancellation question](../explorations/cancellation.md).

## What we explored

Source review on 2026-12-30. No implementation yet.

- [Pi's loop](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L275-L329) checks for steering after the tool batch and follow-ups when it would otherwise finish. [Blood's community agent-toolkit](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood#L84-L107) exposes both queues through a service. Oil still needs to decide when a correction first takes effect and which inputs survive a restart.
- [Cloudflare's AIChatAgent](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/index.ts#L514-L531) also supports merging or debouncing messages. Applications can apply those policies before submission.

Queuing every input would simplify the caller but could leave the model planning around a cancelled game. Exposing both controls makes each application responsible for choosing. Revisit shared defaults if several applications end up making the same choice. See the [run control comparison](../explorations/run-control.md).
