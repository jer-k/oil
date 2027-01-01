# D15 · Enforce configurable limits on each run

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q15 and Q85](../questions.md#execution-limits)

The application can set limits on turns, tool calls, tokens, cost and time. The [agent loop](agent-loop.md) enforces those limits even when no one subscribes to events. A resumed run keeps the budget it has already consumed. When a limit stops the run, Oil tells the caller which limit it reached.

For example, suppose a run can make five tool calls. It checks the calendar four times before the process restarts. The resumed run has one call left. The application chose five for this example.

## What we explored

Source review on 2026-12-30. No implementation tested.

- [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L505-L515) counts tool rounds across restarts. [Cloudflare ThinkHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/types.ts#L809-L826) counts model calls. A single response can request several tools, so these counters answer different questions.
- [Blood's scoped timeouts](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md#L10-L26) can bound an operation in a running process. Oil still needs to track usage in the [primary store](storage.md) to enforce a budget across restarts.

Enforcing budgets through an event subscriber would make it easy to add custom policies, but disabling that subscriber would also disable enforcement. Keeping enforcement in the loop preserves [observational subscribers](events.md) and makes Oil responsible for accounting across failures.

## Deferred until implementation

Test the calendar example across a restart with no subscribers. Decide how to count turns, retries, partially reported usage and time spent waiting for approval. Leave default values, budget extensions and the last allowed turn's tool calls open. Revisit the scope if an application needs a shared daily budget across runs. That could sit above the loop.
