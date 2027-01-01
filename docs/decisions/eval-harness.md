# D21 · Exercise the agent under controlled failures

**Agreed on 2026-12-31** · [Architecture](../architecture.md) · [Q28–Q32 and Q96–Q103](../questions.md#proving-it-works)

[Oil’s eval package](eval-package.md) will support four things.

- **Scenarios** define initial state, inputs and expected outcomes in Blood. The application owns the domain setup, such as a household and its grocery list.
- **Assertions** can inspect what the model received and requested, what handlers ran, what changed in the application and what Oil saved for recovery.
- **Fault injection** uses [dependency injection](dependency-injection.md) to replace or wrap a dependency at the layer under test. A trial can supply a broken tool function or keep that function intact and fail an HTTP call underneath it.
- **Trials** run the same scenario with isolated state, including across different models. A restart within a trial preserves that trial’s durable state. A new trial starts fresh.

The [faux model](faux-model.md) can force a particular path. A live model can choose its own path from the same starting conditions. The [grocery example](../explorations/eval-dependencies.md#one-scenario-two-trials) illustrates both. Scenario syntax, scoring, reports, dashboards and model comparisons can wait.

## Fault injection by layer

| Layer | Example failures to inject |
| --- | --- |
| Model | Return a rate limit error or a malformed response, or interrupt the stream. |
| Tool | Supply a broken handler that fails or returns an invalid result. |
| MCP | Disconnect the client while the server is executing a tool. |
| HTTP | Simulate a timeout, return a 500 status or truncate the response body. |
| Application | Commit a write, then withhold the receipt from the caller. |
| Storage | Fail a transaction while Oil is saving a tool result. |
| Clock | Advance time past the deadline while Oil is waiting to retry. |

## One write, four places to fail

A parent approves adding milk. Use a fresh synthetic household for each proposed trial. First establish a successful run, then vary one dependency at a time.

| Inject the fault here | What the trial does | What to inspect |
| --- | --- | --- |
| Tool function | Fail before calling the grocery service. | Did the loop surface the error? Did any HTTP request escape? |
| HTTP client | Keep the real handler and fail before sending the request. | How does the handler translate the failure? How many attempts did each retry layer make? |
| Grocery service boundary | Let the service commit the write, then drop the reply. | Does Oil have evidence to retry safely, reconcile the write or report uncertainty? |
| Oil’s primary store | Deliver the receipt, then fail the local commit that would save it. Restart Oil. | What survived locally? Did recovery cause another external write? |

The last two cases can leave Oil with the same saved state. The harness can inspect the household independently, but Oil must recover using only evidence it could obtain in production. See [the lost receipt](../explorations/lost-receipt.md) and [retry safety](retry-policies.md).

## What we explored

Source review on 2026-12-31. These are proposed trials. No Oil runtime tests have run.

- [Blood’s wrapping layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L21-L27) let a test interpose on a service. For the lost reply, a wrapper could call the underlying isolated service and withhold its success from the caller. A separate MCP server must wire its own internal dependencies.
- [Blood’s HTTP stub](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/http/client/stub.blood#L23-L44) can fail when opening a request or after returning part of a response body. A stub alone cannot demonstrate that a remote write committed.
- [Blood’s HTTP chaos tests](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/http/chaos_tests.blood#L1-L18) use a reproducible sequence of transport faults and clock changes. That gives us a pattern to explore after we can trigger a single failure reliably.

Scripting only the final tool error would be simpler, but it would skip the handler’s error translation and any HTTP retries. Layered injection costs extra setup. Check whether a trial can prove that the fault actually fired, especially when a retry hides it. [Subscribers](events.md) stay observational. If an interruption requires killing a process at a precise point, investigate host coordination before adding runtime hooks.
