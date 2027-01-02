# Can an eval run the real tool against a synthetic household?

Exploration from 2026-12-30 · [Q96–Q97](../questions.md#proving-it-works) · [D18](../decisions/dependency-injection.md) records the principle. [D21](../decisions/eval-harness.md) covers the harness and [four places to inject a fault](../decisions/eval-harness.md#one-write-four-places-to-fail). The APIs remain open.

> Add milk and eggs to my grocery list if they're missing.

Start each trial with a fresh household that has milk. Give the requester permission to edit the list. Leave the loop, permission checks, tool descriptions, argument validation and grocery handlers in place. Supply a synthetic grocery service underneath the handlers. A read after a write must reflect that write.

Milk and eggs should each appear on the final list exactly once. Inspect the service calls too. An unnecessary second write could be invisible if the service deduplicates items. Let the model choose any valid path. If the simulation cannot answer a request, record the gap separately and never fall back to the live service.

## One scenario, two trials

Proposal for [Q100](../questions.md#proving-it-works). A scenario could be an ordinary Blood function that prepares a fresh household, submits the request above and checks the outcome. The caller supplies a model and can add checks specific to that trial.

| Trial | What the caller controls | What else to check |
| --- | --- | --- |
| Scripted integration test | The [faux model](../decisions/faux-model.md) requests a lookup, then asks to add eggs. | Did Oil give the model the actual lookup result with the matching call ID before it requested the write? |
| Live eval | The live model receives the original request and available tools. | Did it accurately report what changed? Accept any valid sequence of calls. |

Both trials check that only eggs were added and milk stayed untouched. A bulk operation that adds only missing items could satisfy the task in one call. Requiring the live model to follow the script would reject that solution. If the goal is to measure selection of a particular tool, make that an explicit check for that trial.

## Where would evals live?

[Q101](../questions.md#proving-it-works) · Source review on 2026-12-31. [D20](../decisions/eval-package.md) settles the package boundary. The type and function names below are sketches.

A namespace gives a declaration its name in Blood code. A package declares dependencies. Oil will ship two first-party packages in one workspace.

| Possible name | Role in the grocery example |
| --- | --- |
| `oil.agent.Model` | The service the loop asks for the next response. |
| `oil.eval.FauxModel` | A layer implementing that service for the scripted trial. |
| `oil.eval.run` | A helper that runs a caller’s scenario with fresh state for each trial. |

The dependency runs from `oil.eval` to `oil.agent`. Fridgedoor could add `oil.eval` to `test_deps` for ordinary tests. A standalone eval program could list it in `deps`. Fridgedoor owns the grocery scenario in either case. Try an ordinary Blood function before introducing a shared `oil.eval.Scenario` type. If applications want the faux model independently of the runner, consider a smaller `oil.testing` package.

## Two independent choices

- **Which model decides?** Script the model to force a particular sequence when testing the loop. Use a live model to evaluate what it chooses from the same starting state.
- **What answers the tool?** A canned tool result can test the loop in isolation. To exercise the handler, inject the service it calls. Fridgedoor owns the synthetic household. Oil needs to let the application supply it without changing the handler.

## What the script can check

The Fridgedoor prototype used a scripted model with Pi Durable, a real MCP server and an isolated SQLite household. Its crash test interrupted the Durable Object after a successful MCP write. This is a report from the prototype discussion. We have not reproduced it in Oil.

Try that setup later with the [lost receipt](lost-receipt.md). The script requests eggs with a known call ID. Let the real service commit the write, then interrupt Oil before it saves the receipt. The test controls the interruption at the write boundary. The model cannot tell when the database committed.

If Oil calls the model again, inspect the request before answering. Does it contain a verified receipt for that call or evidence that the outcome is still unknown? A fixed “I added the eggs” reply could hide a missing result. Independently inspect the database and count write attempts. If Oil pauses for reconciliation, check that state directly. Leave the recovery policy open.

## One retry across a restart

Proposed check for [Q98](../questions.md#proving-it-works). Can an ordinary Blood test use [Oil’s faux model](../decisions/faux-model.md) and the public runtime interface to prove a [retry limit](../decisions/retry-policies.md) survives a restart?

Allow two model attempts total. Have the first request time out before any assistant message is saved. Once Oil has saved the pending retry, restart it. The conversation still looks exactly the same.

- The test keeps an independent record of provider calls across the restart. It can answer the second call successfully or time out again. It must record any third call as a failure.
- Oil recovers its own attempt count and decides whether to retry. The test never tells Oil how many attempts remain.

Try both outcomes. With success, expect one final answer. With a second timeout, expect the budget to stop the run. Both trials should show exactly two provider calls. The second trial catches a reset counter that the successful trial could miss.

## What we explored

- Blood’s [language guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/language.md#L3-L12) shows dotted names without import statements. The [style guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/style.md#L49-L58) matches namespaces to packages at optional dependency boundaries. The [package guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/packages.md#L3-L24) shows how to declare test dependencies.
- Blood’s [mcp.testing manifest](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/package.blood#L3-L8) explicitly depends on the MCP core and client. Its [Pair declaration](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/testing.blood#L1-L19) gives users the name `mcp.testing.Pair`. We could follow that pattern for Oil.
- [Pi’s response factories](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/ai/src/providers/faux.ts#L112-L119) receive the transcript and can choose a reply based on what the loop actually supplied. This can test context assembly without a live model. Evaluating whether a model chooses the right action still requires a live trial.
- [D07](../decisions/model-provider.md) already lets us swap the model. [D09](../decisions/tools.md) lets the application supply whole tools. Check that the eventual tool API also preserves dependencies below a real handler.
- [Blood's effects guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L21-L47) describes wrapping layers and a constraint on stored function values. A stored function cannot carry ambient services. Try a dispatcher implemented as a service layer that declares its grocery dependency. Verify the same handler can use either implementation before committing to a registry design.
- [Blood's in-memory MCP pair](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/testing.blood#L10-L48) could exercise protocol handling too. For a separate MCP process the server must supply its own test dependencies. Swapping Oil's client alone cannot change the server's internal wiring.

## A small check for implementation

Run the same scripted request twice with fresh state. Confirm that the read and write handlers in each trial see the same service, the second trial starts with only milk and no request reaches a live household. Compare the model's requested arguments, the actual service calls and the final list. For a restart within a trial, preserve that trial's list independently of [Oil's recovery store](../decisions/storage.md). See the [lost receipt](lost-receipt.md).

The [tool dispatch experiment](tool-dispatch.md) verified a smaller check through Oil's public API. One grocery handler ran twice in each of two fresh trials using two synthetic service layers. It checked the service calls and the receipts visible to the program.
