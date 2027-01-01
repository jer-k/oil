# D31 · All tool calls go through Code Mode

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q99 and Q16](../questions.md#building-the-first-model-and-tool-loop)

Code Mode is Oil’s only path to tools. The [agent loop](agent-loop.md) can answer without tools. When the model needs tools, it submits a program to Code Mode. Even a single lookup goes through that path. There is no direct model-to-tool fallback.

The application still [supplies tools](tools.md). A script can use native Blood functions, MCP tools and eval fixtures through the same host. Oil applies [authorization and agent permissions](permissions.md), limits and [recovery rules](tool-recovery.md) to each actual tool call. The model receives the program’s result. The durable history and evals must still account for nested calls.

The model’s call ID identifies the enclosing Code Mode request. A script can call the same tool twice, so that ID alone cannot distinguish the two [saved calls](tool-call-identity.md). [D33](executor-recovery.md) assigns program resumption to the executor. See [parallel calls on restart](executor-recovery.md#parallel-calls-on-restart) for the order a script observed. How to identify nested calls remains open. [D32](code-mode-executor.md) makes the executor replaceable. The first language and sandbox remain open.

Offering direct calls as well would save program generation for simple lookups. One path gives Oil one place to observe and control tool use, and gives us executable programs to explore [reusing across runs](../explorations/automations.md). It also makes sandbox reliability and the model’s ability to write valid code important even for a single lookup. Revisit if evals show frequent failures or unacceptable overhead on simple tasks.

## What we explored

Source review on 2027-01-01. No runtime was tested.

- [Cloudflare Code Mode](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/) exposes one execution tool. [Codex](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tools/src/tool_executor.rs#L18-L96) also supports mixed exposure. We chose the simpler model interface.
- [Pi Durable’s restart tests](https://github.com/earendil-works/pi/blob/0c0e2bfd456dc135594e7dc67c9ac3ca90640d58/packages/durable/test/codemode.test.ts#L208-L253) distinguish restarting the script from repeating a completed call. [Our comparison](../explorations/code-mode.md) covers Blood’s Lua host and the third-party BloodJS engine. Oil would still own dispatch, policy and recording.
