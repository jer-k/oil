# D27 · Recover at the tool call boundary

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q02](../questions.md#what-can-oil-promise) · [Q19](../questions.md#building-the-first-model-and-tool-loop)

Oil treats one tool call as one [step](execution-vocabulary.md), however many operations the handler performs. Oil records the request, its own attempts and the evidence it receives. A tool can participate without adopting Oil’s runtime, exposing internal steps or implementing a recovery API.

Imagine a third-party tool on Datadog’s MCP server performs several writes and the connection drops. Oil cannot tell which writes committed from the disconnect alone. It preserves the unknown outcome and uses any trustworthy evidence available for that call. [Automatic retry](retry-policies.md) requires an explicit guarantee that covers repeating the whole call. A local operation ID alone provides no such guarantee.

Requiring each internal operation to be recoverable would give Oil finer control over partial completion but would require cooperation from every tool implementation. If an application wants Oil to manage two operations independently, it can expose two calls. Revisit the boundary if a concrete integration exposes individually resumable operations that cannot be represented this way.

## What we explored

Source review on 2027-01-01. The Datadog scenario is hypothetical. No external calls were made to Datadog.

- [Blood’s MCP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/client/README.md) provides a way to invoke remote tools. Oil can use the same [tool boundary](tools.md) for a native handler and a remote call.
- [The tool effects comparison](../explorations/tool-effects.md) separates safe retries from receipt lookup. A grocery receipt might tell us nothing about a notification sent by the same handler. [D28](tool-definitions.md) settles where Oil learns about those capabilities.
