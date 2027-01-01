# How would Oil’s steps appear in an OpenTelemetry trace?

Source review on 2026-12-31 · [Q104–Q106](../questions.md#before-choosing-an-execution-model) · [Durable execution](durable-execution.md)

We want to trace each step. OpenTelemetry names the work a caller observes. Oil also needs to identify unfinished work after a restart. The following mapping is a proposal. No instrumentation has been implemented.

## One uninterrupted run

For [milk and soccer](durable-execution.md), suppose both tools succeed on the first try. The span names below use illustrative tool names and a placeholder for the requested model.

```text
invoke_agent fridgedoor
├── chat <model>
├── execute_tool add_groceries
├── execute_tool lookup_calendar
└── chat <model>
```

Under [D31](../decisions/code-mode.md), the first inference requests a script that calls two tools. Oil returns the script’s combined result to the second inference. The model call ends before tool execution starts. A turn can group these operations without adding another span.

| Oil concept | OpenTelemetry mapping |
| --- | --- |
| Thread | Put the existing thread ID in `gen_ai.conversation.id` on related spans. A thread can span many traces. |
| Run | An in-process agent invocation uses `gen_ai.operation.name = invoke_agent`, `gen_ai.agent.name = fridgedoor` and span kind `INTERNAL`. A durable run may outlive an invocation. |
| Model step | A client inference span. For the OpenAI Responses example, use `chat`, `gen_ai.provider.name = openai`, `gen_ai.request.model` and `openai.api.type = responses`. Record response model, response ID and token usage when available. |
| Tool step | An `INTERNAL` span with operation `execute_tool`, `gen_ai.tool.name` and the model’s `gen_ai.tool.call.id` when supplied. A tool request alone does not establish that the handler ran. |
| Turn, durable step and attempt | The reviewed GenAI registry supplies no generic identifiers for these. Possible Oil attributes include `oil.turn.index`, `oil.step.id` and `oil.attempt.number` on the relevant spans or events. |

## What changes after a crash?

In the interrupted example, the calendar lookup times out and the process dies during backoff. The next process must be able to resume from the [primary store](../decisions/storage.md) even if no spans were exported.

- **Within one call**, keep automatic retries under the same logical operation span. Record attempts as events or child spans when useful. A retry inside the HTTP client need not consume a new Oil step.
- **Across a restart**, consider a new span for resumed work with the same `oil.run.id` and `oil.step.id`. Link to the earlier span if its context survived. Keep recovery independent of sampling, exporter delivery and the lifetime of any span.
- **When reading saved results**, avoid emitting a second execution span for the completed grocery write. A replayed result and a second write should be distinguishable.

The `oil.*` attributes are examples. Keep the provider’s call ID, Oil’s operation identity and OpenTelemetry’s span ID distinct. Leave prompts, household records, tool arguments and results out of the initial trace example.

## What we explored

- The [GenAI v0.1.0 release](https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0) marks these conventions as development. Its [agent section](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/gen-ai/gen-ai-agent-spans.md#L170-L238) uses `invoke_agent` when the model controls tool selection. Application-defined workflows have a separate operation. The [attribute registry](https://github.com/open-telemetry/semantic-conventions-genai/blob/v0.1.0/docs/registry/attributes/gen-ai.md) associates conversation IDs with threads and agent IDs with hosted agent resources. [Proposal #402](https://github.com/open-telemetry/semantic-conventions-genai/issues/402) discusses run and step IDs. Those proposed fields are absent from the reviewed registry.
- The newer development guidance for [inference](https://github.com/open-telemetry/semantic-conventions-genai/blob/753c589d59b8e5d3224059f5579ed4d460d3da5d/docs/gen-ai/registry/spans/gen_ai.client.inference.md#L12-L49) and [tool execution](https://github.com/open-telemetry/semantic-conventions-genai/blob/753c589d59b8e5d3224059f5579ed4d460d3da5d/docs/gen-ai/registry/spans/gen_ai.execute_tool.md#L12-L66) includes automatic retries in a logical call. The [OpenAI reference example](https://github.com/open-telemetry/semantic-conventions-genai/blob/753c589d59b8e5d3224059f5579ed4d460d3da5d/reference/scenarios/openai/scenario.py#L572-L595) uses `chat` for a Responses API call. The [MCP client guidance](https://github.com/open-telemetry/semantic-conventions-genai/blob/753c589d59b8e5d3224059f5579ed4d460d3da5d/docs/mcp/registry/spans/mcp.client.md#L24-L34) recommends enriching an existing tool span when the client can reliably detect it.
- [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L84-L90) traces an active phase through its commit and persists trace context for later phases. A durable wait can outlive the span. This is useful precedent for Q106.
- [Blood’s telemetry guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/telemetry.md#L58-L69) lists an OpenTelemetry tracer, attributes, span links and an in-memory exporter. Try the example with the [faux model](../decisions/faux-model.md) and local tools. Check whether the chosen Blood API can express span kinds, parentage, attributes and links before selecting it.
