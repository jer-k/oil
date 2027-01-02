# Can the same tool handler run against two synthetic services?

2027-01-01 · [Issue #5](https://github.com/jer-k/oil/issues/5) · [Q49 and Q99](../questions.md#building-the-first-model-and-tool-loop)

## Setup and expectation

The faux model submits a program to an executor double. The program asks to add the same grocery item twice, then submits a blank item to exercise validation. Oil should save two distinct attempts for the equal requests and keep the blank request without an attempt. The model should see exactly one matching program result with both receipts. Change the grocery service underneath the handler and its receipts should change with it. A second test drives the same Oil dispatcher with a scripted calendar tool that can succeed or fail.

## Observations

- A disposable cross-package probe on Blood 0.0.30 ran one native grocery handler against two synthetic layers before we chose the registration API. The [consumer test](../../eval/tool_dispatch_tests.blood) repeats that check through the real loop. Both service layers observed exactly two normalized `eggs` arguments. One produced receipts from its in-memory list and the other returned scripted receipts. The invalid argument never reached either service. Each second inference received the original prompt, the program request and one matching summary.
- The [dispatch tests](../../agent/tool_dispatch_tests.blood) verified that the request was committed before validation and the attempt before the handler. Nine injected append failures covered the nested records and the enclosing program outcome. The executor deliberately kept asking for tools and returned its summary. Oil returned the injected error, preserved the exact committed prefix and stopped further dispatch. The test also distinguished a saved request without an attempt from a saved attempt without an outcome. An explicit executor failure after a committed tool failure preserved both failures and left the next run free to start.
- The generated dispatch test passed 1,024 sampled seeds. Each case used four programs across two runs with a reused model call ID. It varied the number of calls and mixed repeated inputs, unknown tools, invalid inputs, successes and handler failures. The existing model and loop sweeps each passed 1,024 seeds too.
- The bounded history test checked 247 combinations of 13 reachable program prefixes and 19 candidate events. It covered a program with up to two sequential calls, mismatched identities, duplicate or out-of-order records and attempted program completion with an unfinished call. It checked both reconstruction and rejection by the in-memory store. This is exhaustive over the listed prefixes and events.
- Four disposable mutations failed their targeted tests. We removed the journal failure latch, allowed program completion with an unfinished call, accepted a result for the wrong attempt and bypassed validation.
- All 19 native tests, check and lint passed with a fresh cache and only loopback available.

## Tradeoffs and limits

Applications implement [`ToolRegistry`](../../agent/tools.blood) as a Blood layer with an exact-name lookup, side-effect-free validation and invocation. Inputs and successful outputs are Blood JSON values. Tool errors distinguish a rejected request from a handler failure with an application code and message. The definition is a name and description. Oil saves the selected definition with the original request so a later check can use the same facts. Each application writes its own name routing and validators. Tool discovery, schema conventions and declaration of recovery capabilities are open.

The [executor](../../agent/executor.blood) gets a synchronous callback scoped to one program. Oil keeps the callback's state and store in the loop. Calls are sequential. The conversation's run number, turn number and one-based tool ordinal identify the logical call and step. A committed dispatch intent adds attempt number one. A rejected request consumes an ordinal without starting an attempt. The derived turn retains the parent program and its calls. Only the enclosing result enters model messages.

The callback reports a journal failure by returning `None`. Oil remembers the first failure and stops the run even if the executor continues. A handler error remains an ordinary outcome the program can handle. The in-memory checks cover reconstruction while the store lives. Process loss, retries, parallel calls, script engines and MCP remain later work. The next experiment asks how [#6](https://github.com/jer-k/oil/issues/6) attaches the requester and enforces authorization before the nested attempt starts.

## Reproduce

From the workspace root on Blood 0.0.30, use the following commands. For network isolation, open `unshare -Urn sh` and use a fresh `XDG_CACHE_HOME` outside the workspace. For a generated failure, replace the sweep with `--seed` and the reported seed.

```sh
export BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1
blood test --engine native
blood test --engine native -k 'generated nested calls' --seeds 0:1024
blood test --engine native -k 'loop records generated program' --seeds 0:1024
blood test --engine native -k 'faux model follows generated' --seeds 0:1024
blood check
blood lint
```

## What we explored

- The [synthetic household proposal](eval-dependencies.md) asked whether the handler's service could change independently. Blood's [effects guide](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/docs/guide/effects.md) describes layers and inline callbacks. The probe and consumer test verified both on the pinned compiler.
- [D29](../decisions/tool-call-identity.md) and [D31](../decisions/code-mode.md) distinguish the nested call from the enclosing model request. The generated test exercised reused model IDs and equal tool inputs. The [inner loop experiment](inner-loop.md) supplied the ordered commit model. The injected failures tested that model at the nested boundary.
