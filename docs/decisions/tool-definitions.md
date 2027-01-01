# D28 · The tool definition is authoritative for recovery

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q19](../questions.md#building-the-first-model-and-tool-loop) · [Q92](../questions.md#retry-policies)

Oil takes recovery capabilities solely from the tool’s own definition. An adapter can translate what the tool declares. Neither the adapter nor application configuration can add or override a guarantee. [Retry policies](retry-policies.md) can limit or disable eligible retries.

Imagine a Datadog MCP tool times out after dispatch. Its definition says nothing about safe repetition. Even with three retries configured, Oil preserves the unknown outcome. The tool remains available for ordinary use under the usual [permissions](permissions.md).

Application overrides could enable more automatic recovery for tools with incomplete definitions. They would also leave two sources of truth that could drift when a server changes. We accept fewer automatic retries. Revisit this if an actual integration has a documented recovery guarantee its tool definition cannot express.

## What we explored

Design review on 2027-01-01. The timeout is hypothetical.

- [Blood’s MCP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/client/README.md) provides access to remote tools. Oil needs to interpret the definitions it receives for [whole calls](tool-recovery.md).
- [Tool effects](../explorations/tool-effects.md) distinguishes safe repetition from receipt lookup. Oil cannot infer one from the other. [D29](tool-call-identity.md) applies this distinction to MCP retries.
