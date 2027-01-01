# What can Oil learn from Threads?

Source review and local tests on 2026-12-31 · [Threads at fb3092c](https://github.com/useagenthq/threads/tree/fb3092c6835c9aefc7b26b93262dd2a90a087e32) · [Q01–Q05](../questions.md#what-can-oil-promise) · [Q102–Q103](../questions.md#proving-it-works)

## What we explored

The TypeScript implementation of Threads uses the same [rerun function](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/evals/rerun.ts#L165-L201) for offline evals and [recovery tests](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/conformance/recover.ts#L9-L69). It imports recorded history into an isolated in-memory store, supplies scripted dependencies, calls the ordinary resume loop and collects the new events. A test can start with an unfinished operation and ask what the runtime would do next.

This fits [Oil’s package boundary](../decisions/eval-package.md). Can a Blood test supply history, a clock and a tool, call the public resume operation and inspect what happened? If the harness has to implement its own retry logic, it could pass while the real runtime is broken.

## Follow one interrupted write

1. [Dispatch](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/dispatch.ts#L135-L169) handles reads separately. For a write it records the start of an attempt and checks that the worker still owns the work before calling the adapter. The [operation key](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/fold/state.ts#L256-L262) uses the originating branch and call ID. A retry increments the attempt number while preserving the key.
2. [Rebuilding state](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/reduce/reduce.ts#L13-L53) yields separate information about pending calls, external operations and conversation entries. A pending call can already have a committed result.
3. [Recovery](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/recover.ts#L156-L242) can reconstruct the model-facing tool result from saved output. The [normal success path](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/dispatch.ts#L303-L321) appends the commit and tool result together. The separate recovery case tests what to do if history contains just the commit.
4. When only intent survives, [the recovery rules](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/settle.ts#L27-L149) depend on the tool. A provider can deduplicate retries for a limited time, or the adapter can look up the operation. A lookup that might be stale cannot prove absence. Without sufficient evidence, the run waits for help.

Three details are worth keeping for Oil. The retry window starts with the earliest attempt that could have reached the service. An old worker can lose ownership after recording intent but before dispatch. A saved compaction summary can survive a crash before its application to the conversation. See the [ownership and retry tests](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/loop/safety.test.ts#L42-L94) and [compaction test](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/loop/manual-resume.test.ts#L162-L203).

## What the tests demonstrated

Four of the six interrupted histories we ran are below. Counts cover work performed during recovery in a scripted service.

| Starting history | Observed recovery |
| --- | --- |
| [Email output committed, model result missing](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/spec/conformance/cases/effect-crash-after-commit-before-result/expected.threads-ts.json) | Rebuilt the result. Zero email sends. |
| [Card charge interrupted within the deduplication window](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/spec/conformance/cases/effect-crash-after-begin-idempotent/expected.threads-ts.json) | One retry sent. Zero new charges. |
| [Two interruptions, first attempt outside the window](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/spec/conformance/cases/effect-dedup-window-from-first-attempt/case.json) | Paused without sending again, even though the last attempt was recent. |
| [Refund lookup returns an inconclusive absence](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/spec/conformance/cases/effect-reconcile-not-found-not-final-parks/expected.threads-ts.json) | One lookup, zero refund attempts. Paused for resolution. |

The [test runner](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/conformance/recover.ts#L54-L86) counts dispatches, lookups and new executions independently. For the [lost grocery receipt](lost-receipt.md), a correct retry might produce two requests and exactly one grocery mutation. Asserting that the handler ran once would reject that solution.

## What a saved case can prove

[saveCase](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/thread/save-case.ts#L26-L79) selects a completed turn, saves the preceding history and separates the input, recorded model replies, tool responses and caller-authored assertions. Their turn starts at user input and can span multiple model calls. Compare this with [Oil’s run and turn](../decisions/execution-vocabulary.md). A [test](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/thread/save-case.test.ts#L260-L278) rejects an unfinished turn. Interrupted recovery fixtures are authored separately.

A saved case can report why it cannot run offline. [Recorded tool responses](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/stubs.ts#L4-L53) match the tool, arguments and occurrence. If Luna reads the grocery list once more than Astra, the recording can run out. Keep [stateful household trials](eval-dependencies.md) available for alternate paths. The [offline round trip](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/evals/round-trip.test.ts#L25-L72) verifies zero live model calls and catches a changed scripted result. It does not measure a live model’s judgment.

## One Blood exercise to consider

Start with one synthetic grocery operation and a history ending just after intent. Keep the saved history identical. Through [Blood service layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L11-L25), supply a service that finds the receipt, one that can prove the write never happened and one whose lookup may lag. Check the newly appended facts, lookups, dispatches and list mutations. Run recovery again to see if it repeats settled work.

Blood provides the ability to vary the service. Oil would supply the interpretation of each answer. This would let us explore [D26](../decisions/durable-facts.md) without a live model or MCP server. The exercise and recovery rules remain proposals.

## Reproducing the Threads tests

In a temporary copy of the pinned revision, install only the core dependency at the repository root, generate the TypeScript sources and run from the TypeScript workspace so its test preload blocks real models. Used Bun 1.2.21 and Zod 4.6.5.

```sh
npm install --prefix "$PWD" --no-save --no-audit --ignore-scripts --no-fund zod@4.6.5
bash scripts/generate.sh ts
cd typescript
bun test ./packages/core/test/loop/safety.test.ts ./packages/core/test/loop/manual-resume.test.ts \
  ./packages/core/test/thread/save-case.test.ts ./packages/core/test/evals/round-trip.test.ts \
  ./packages/core/test/evals/live-effects.test.ts
bun test ./packages/core/test/conformance/runner.test.ts -t 'effect-(crash|dedup|reconcile|confirmed)'
```

34 focused tests and 12 conformance checks passed. The latter cover six SQLite round trips and six recoveries. These tests use scripted dependencies and simulated interruptions. We did not test real process termination, live providers, the Python implementation or any Oil runtime.
