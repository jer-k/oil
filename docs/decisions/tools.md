# D09 · Outer layers supply tools to the agent loop

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q49](../questions.md#building-the-first-model-and-tool-loop)

The application or an outer agent layer chooses the tools available to the [loop](agent-loop.md) and passes them in. A tool can be a native Blood function, an MCP tool or a scripted fixture. Under [D31](code-mode.md), only Code Mode exposes those tools to scripts. Tool results return to the program. The loop returns the program’s result to the model with the matching call ID. The caller chooses how the tool does its work.

For example, Fridgedoor could supply a calendar lookup backed by its MCP server. A local prototype could supply a Blood function. An eval could supply a fixture that always returns a 6 pm soccer game. All three should exercise the same loop.

## What we explored

Source review on 2026-12-30. No Oil interface has been implemented.

- [Blood's MCP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/client/README.md) gives us a way to expose an existing server's tools. Requiring MCP for every tool would give us one protocol but would make local functions and fixtures speak it too.
- [agent-toolkit's scripted test](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/loop_tests.blood#L525-L565) supplies the model and tool runtime independently through Blood layers. That lets an eval replace either one.

The [permissions exploration](../explorations/permissions.md) asks when a supplied tool may run and when Oil should pause for approval.

Before choosing the registration API, check whether an [eval can replace a handler’s dependencies](../explorations/eval-dependencies.md) while keeping the handler itself.

Oil still needs a common way to describe a tool, validate a request and report a result. Whether callers pass values directly or provide a Blood service remains open. Revisit the boundary if an implementation needs the loop to understand its transport.
