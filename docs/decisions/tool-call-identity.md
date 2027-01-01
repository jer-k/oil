# D29 · Retry the saved tool call

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q03](../questions.md#what-can-oil-promise) · [Q19](../questions.md#building-the-first-model-and-tool-loop)

Use the [saved step](execution-vocabulary.md) and its call identity to identify the work. Under [D31](code-mode.md), the model supplies the enclosing Code Mode call ID. Oil must distinguish nested calls within it. The exact representation is open. A retry is another attempt at that step. A fresh tool call gets its own step even when its arguments match.

Reuse a recorded result. If an MCP call may have run and the outcome is unknown, a trusted server’s `readOnlyHint` or `idempotentHint` makes it eligible for retry with the saved arguments. Recheck [policy](retry-policies.md), permissions, cancellation and limits. Otherwise preserve the uncertainty.

A separate operation key could connect several calls to one business action, but only a cooperating service could enforce it. Keep any tool-specific key in the saved arguments. Revisit if a real integration needs to correlate work across different steps.

## What we explored

Specification review on 2027-01-01. No runtime test.

- [MCP annotations](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) describe repeated effects. [MCP request IDs](https://modelcontextprotocol.io/specification/2026-07-28/basic#requests) correlate requests and responses. Neither supplies a duplicate receipt. See [the comparison](../explorations/tool-effects.md#what-mcp-already-covers).
- [Blood’s MCP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/client/README.md) handles remote calls. Oil tracks attempts across restarts in its [event history](event-recovery.md).
