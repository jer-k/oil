# D18 · Let applications replace each external dependency independently

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q96–Q97](../questions.md#proving-it-works)

An application can replace any external dependency through its ordinary Blood wiring. The [loop](agent-loop.md) and real [tool handlers](tools.md) run unchanged. Oil needs no eval mode.

For example, Fridgedoor can script the model and exercise its real MCP server against an isolated household database. It can also keep the live model and supply a synthetic grocery service underneath the same handlers. These choices stay independent of the clock, requester identity and Oil's primary store. On resume, the host must reconnect the run to the right dependencies for that trial. Each process owns its wiring.

## What we explored

Source review on 2026-12-30. No Oil runtime tests have run.

- [Pi’s faux provider](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/ai/src/providers/faux.ts#L516-L545) lets a script inspect the actual request before responding. [Pi Durable’s compaction tests](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-compaction.test.ts#L101-L131) use this to distinguish agent requests from summary requests and hold a response until cancellation. Oil can explore this through the [existing model boundary](model-provider.md).
- [Blood’s services and layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L21-L47) let callers supply implementations. Stored functions cannot carry ambient services. Verify that tool dispatch preserves the caller’s wiring in the [grocery example](../explorations/eval-dependencies.md).

Replacing whole tools alone would simplify registration, but it would bypass the handler code that translates arguments into writes. Independent replacement costs us more wiring and requires an explicit owner for each dependency across restarts. Revisit the boundary if swapping a service forces a second handler or a separate path through the loop.
