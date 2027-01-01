# D16 · Support global and per-tool retry policies

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q92–Q93](../questions.md#retry-policies)

Applications can configure a global retry policy and policies for individual tools. Oil can retry transient model failures. A tool call is eligible for automatic retry only when the tool explicitly declares that repeating it is safe under the circumstances. Under [D28](tool-definitions.md), neither global nor per-tool policies can grant that permission.

Retries respect the run's [execution limits](execution-limits.md). Attempts already spent and pending retries survive a restart. [Cancellation](cancellation.md) prevents further attempts, including retries scheduled before the stop.

A calendar lookup that times out can run again if the tool declares it safe. If a grocery write times out, the service may already have added milk. Unless the tool can safely repeat that same operation, Oil must preserve the [uncertain outcome](../explorations/lost-receipt.md).

## What we explored

Source review on 2026-12-30. No runtime experiment yet.

- [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L339-L343) and [Cloudflare ThinkHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/types.ts#L250-L284) require an explicit opt-in to rerun an interrupted tool. Oil applies that principle to automatic tool retries.
- [Blood's HTTP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/http/client/retry.blood#L1-L48) already supports backoff, server retry hints and a deadline. Relying solely on transport retries would simplify the loop but leave recovery across restarts and native tool calls to each adapter.

Oil needs to coordinate attempts across layers. Revisit where retries run if a provider hides attempts from the loop. Defer exact counts, delays, failure classification and how per-tool settings combine with global settings until implementation.
