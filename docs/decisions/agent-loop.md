# D06 · The agent loop is Oil’s base primitive

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q40](../questions.md#composing-an-agent)

Oil starts with an agent loop. Under [D31](code-mode.md), the loop gives the model the current conversation and Code Mode. When the model submits a program, Oil runs it, adds its result to the conversation and calls the model again. The model can also answer directly.

For example, a parent asks, “What can we make for dinner before soccer?” The model might look up the game time, use that result to choose a recipe search, then suggest a meal. The loop can support that sequence without Fridgedoor prescribing the steps in advance.

## Why start here?

We want to understand how that interaction works and what it takes to resume it after an interruption. Pi and Pi Durable are reference points for studying those two questions. Both [agent lifetimes](../project.md#agent-lifetimes) need the loop.

We considered starting with a general workflow engine and making the loop optional. That would let Oil run predefined workflows with no model at all. It would also ask us to design recovery for arbitrary workflows before we understand what one interrupted agent turn needs. We can revisit that tradeoff if Fridgedoor gives us a concrete reason to support standalone workflows.

## What we explored

Reviewed 2026-12-30. We read documentation, source and tests. We haven't compiled these packages together or chosen a dependency.

**Oil can own the loop and reuse a model client.** The distinction matters as soon as a model asks to look up the soccer game. A client can return that request to Oil. A library that also runs the loop can execute the lookup, send the result back to the model and return the dinner suggestion before Oil regains control.

### Pi and the AI SDK

- [Vercel AI SDK](https://ai-sdk.dev/docs/agents/building-agents) is our familiar reference. Its `ToolLoopAgent` handles repeated model calls and tool execution. [Pi's loop](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L170-L319) shows how tool results, steering messages and queued follow-ups affect whether another turn begins.
- [Cloudflare's harness guide](https://developers.cloudflare.com/agents/harnesses/#choose-an-approach) recommends Pi for most new agents. It still lists Think for AI SDK chat and [supports the AI SDK for model access](https://developers.cloudflare.com/agents/models/ai-sdk/). The recommendation concerns who manages the conversation and recovery.
- [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L341) records a tool call before executing it. After an interruption, it only reruns calls marked safe to replay. Other calls return an interruption error. [Cloudflare's PiHarness](https://developers.cloudflare.com/agents/harnesses/pi/) connects that harness to storage and wakeups in a Durable Object. This gives us a recovery policy to study without committing to a host.

### What Blood provides

I found HTTP and server-sent events, MCP and testing tools in [Blood's first-party catalog](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/README.md). I found no first-party agent loop or multi-provider model SDK there. The [MCP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/client/README.md) and [in-memory client/server pair](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/testing.blood#L1-L48) could exercise tool calls later. Oil would still decide when to call a tool and how to feed the result back.

Two community libraries expose the boundary we'd want to test.

| Model client | What Oil could use | What the library handles if we delegate the loop |
| --- | --- | --- |
| [Type O](https://github.com/oorestisime/type-o/blob/a183c25d0ce76ac4562d199b47b70fe36552dc20/ai/chat.blood#L78-L110) | `Chat.send` adds an assistant answer to the conversation and exposes tool calls in its parts. [`Models` has a scripted fake](https://github.com/oorestisime/type-o/blob/a183c25d0ce76ac4562d199b47b70fe36552dc20/ai/models.blood#L5-L34). | [`Chat.run_tools`](https://github.com/oorestisime/type-o/blob/a183c25d0ce76ac4562d199b47b70fe36552dc20/ai/chat.blood#L224-L240) calls handlers and appends results until the model finishes or hits a limit. |
| [aiconnect.blood](https://github.com/calionauta/aiconnect.blood/blob/118f8af674888f2f498386c280a8c1397dcd9eb8/src/client.blood#L1-L18) | `generate_text` and `stream_text` return [tool calls and a finish reason](https://github.com/calionauta/aiconnect.blood/blob/118f8af674888f2f498386c280a8c1397dcd9eb8/src/types.blood#L1214-L1226). [`Ai.Stub`](https://github.com/calionauta/aiconnect.blood/blob/118f8af674888f2f498386c280a8c1397dcd9eb8/src/service.blood#L2220-L2244) supplies offline responses. | [`run_tools`](https://github.com/calionauta/aiconnect.blood/blob/118f8af674888f2f498386c280a8c1397dcd9eb8/src/client.blood#L223-L315) drives the loop and can pause for a decision. |

### Blood implementations worth reading

- **Call services directly.** The Pi-inspired [agent-toolkit loop](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/loop.blood#L857-L920) declares its model, tool and event dependencies with `needs`. Its [scripted test](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/loop_tests.blood#L525-L565) supplies a tool request, a fake result and a final answer through Blood layers. This is the closest example to our original eval idea.
- **Return the next action.** [Hemo's loop](https://github.com/HendryAvila/hemo/blob/2ef97efa26dbff05a22bb75a627e7b2f61eb2d4a/pkg/core/lib.blood#L276-L374) tells the host to call the model, request approval or run a tool. The [test](https://github.com/HendryAvila/hemo/blob/2ef97efa26dbff05a22bb75a627e7b2f61eb2d4a/pkg/core/lib.blood#L545-L572) feeds the results back one at a time. That gives the host an explicit place to save progress.
- **Inspect the crash window.** [bloody-agents](https://github.com/hlix-ai/bloody-agents/blob/8893b0de5cecb1c581b6eec5c31d0a33b2d65556/packages/agents/agent.blood#L194-L249) uses [a pinned Type O client](https://github.com/hlix-ai/bloody-agents/blob/8893b0de5cecb1c581b6eec5c31d0a33b2d65556/packages/agents/package.blood#L10-L17) inside its own loop. It reuses saved results, but the handler runs before the result is saved. That gap is our [lost receipt](../explorations/lost-receipt.md). Compare [nanocode-blood's recovery path](https://github.com/nanocodexyz/nanocode-blood/blob/3a3a4cdb0796d4f78133f832b8c6d0f87a79e1c7/core/engine.blood#L736-L772), which marks missing outcomes as uncertain.

## First model provider

[OpenAI first](model-provider.md) records how we plan to use a ChatGPT subscription locally, what Oil owns during a tool call and which parts of the provider we want to swap out.

## What else does the loop need?

Exploration on 2026-12-30. We have agreed on the [model provider](model-provider.md), [storage](storage.md), [caller-supplied tools](tools.md), [permissions](permissions.md) and the [role of subscribers](events.md). These questions remain open.

| Responsibility | A question for one Fridgedoor turn |
| --- | --- |
| [Context](../explorations/context.md) | Which household instructions, messages and tool results should the next model request include? What stays in storage? |
| [Events and Watch](events.md) | Given [the commit rule](event-durability.md), how should Watch reconcile partial text with the saved answer after a reconnect? |
| [Run control](../explorations/run-control.md) | After the application [queues a follow-up](message-handling.md), what happens to that request if the parent [cancels the run](../explorations/cancellation.md)? |

[Pi's loop configuration](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/types.ts#L190-L337) exposes context transforms, turn decisions and tool hooks. [Blood's community agent-toolkit](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood#L5-L108) separates tool preparation and execution, context, events, message queues and cancellation into services. Both give us ideas to test against the same [loop questions](../questions.md#building-the-first-model-and-tool-loop).

## What remains open

**Proposed first exercise.** Use an [in-memory primary store](built-in-durability.md) and a test double for the executor. Have the faux model submit a Code Mode program that requests the soccer schedule once, then suggest dinner. Check that the second model input contains the original tool call and exactly one result with the matching call ID. A direct answer should finish without a tool call. This can run offline.

Compare a loop that calls Blood services with one that returns the next action. Before adopting a model client, check its compatibility with our chosen Blood version and whether we can inspect that second input. How much of the conversation should Oil own if the client already updates it?

[Questions about the loop](../questions.md#building-the-first-model-and-tool-loop) · [Decision log](../decisions.md)
