# Can the inner loop record work before it dispatches?

Experiment on 2027-01-01 · [Issue #4](https://github.com/jer-k/oil/issues/4) · [First experiment](../questions.md#before-the-first-experiment) · [D25](../decisions/event-recovery.md) · [D26](../decisions/durable-facts.md) · [D36](../decisions/built-in-durability.md)

## Setup and expectation

On Jeremy’s Linux x86-64 laptop, use [Blood 0.0.30 and Clang 22.1.8](blood-workspace.md#setup). Wire the existing `Model.Faux`, a scripted executor double and `PrimaryStore.Memory()` into `oil.agent.run`. The fixtures use a synthetic household calendar and the workspace adds no dependencies.

For “When does soccer start?”, expect an accepted user message, an inference intent and its program response, a program intent and its result, then another inference intent and its final answer. The second inference should see one result immediately after the program request, carrying the same call ID. A direct answer should finish after one inference. An append failure should stop the loop at the last committed fact and prevent any dispatch that depends on the failed append.

## Observations

- All 14 native tests passed with only loopback available and a fresh cache. The [loop tests](../../agent/loop_tests.blood) checked direct answers across two runs, exact model inputs and earlier turns across multiple programs, and explicit model and executor errors. Test wrappers read the store at dispatch and checked that the corresponding intent was already committed. A mismatched executor result left the original attempt waiting for an outcome. Rebuilding twice returned the same state and left the store and call logs unchanged.
- Fault injection rejected each of the seven appends in the one-program trace in turn. The test checked the injected error, the exact committed prefix and both dependency call counts. A rejected intent blocked dispatch. A rejected outcome after dispatch left an uncertain attempt and prevented a new run. The [store tests](../../agent/history_tests.blood) also checked stale appends and independent installations.
- The [generated loop test](../../agent/loop_tests.blood) passed a separate sweep of 1,024 seeds. It varies program counts from zero through six, call IDs, source, fixture results and answers. Each case checks the full journal, the rebuilt turns and the exact transcript at each inference. This is sampled evidence.
- The [bounded transition test](../../agent/history_tests.blood) checked all 180 combinations of 12 reachable prefixes and 15 representative next events. Its reference traces cover one run with at most one program and two turns, explicit failures and accepting a new run at a terminal prefix. The alphabet includes wrong attempt identities and a mismatched call ID. For rejected events, the test checks that the store keeps its exact prefix and still accepts a legal append. This is exhaustive within that finite model.
- Four disposable changes triggered their targeted test assertions. The changes dispatched before an intent, swallowed an append error, accepted a mismatched result or wrote a fact before validating it. Check and lint passed on the actual change.

## Tradeoffs and limits

One store installation owns one conversation. The [primary store](../../agent/store.blood) reads an owned history and atomically appends a valid fact at the expected length. The length check detects an append against a stale snapshot. Exclusive ownership remains a host responsibility under [D30](../decisions/agent-concurrency.md).

The [loop](../../agent/loop.blood), [rebuild](../../agent/history.blood) and in-memory store share the same transition rules. Each inference input and program request can be derived from the prefix at its intent, which avoids copying a full request into each event. A turn has one inference step and, when requested, one program step. Each step has one attempt in this experiment. Run and turn numbers are local to the conversation. The executor call ID associates a result with its request within that attempt.

A ready step has no committed dispatch intent. An attempt waiting for an outcome may have run. A saved explicit error completes the attempt and ends the run. For an explicit executor error, the execution history retains the failed program and its error. Later model requests omit the unmatched program message so they contain complete request/result pairs. A run with any pending work blocks new runs. The experiment rebuilds state in memory and leaves persistence, restart and resumption to later issues.

The next question is how a program can ask Oil to dispatch a registered tool and retain the identity of that nested call. [Issue #5](https://github.com/jer-k/oil/issues/5) · [D31](../decisions/code-mode.md)

## Reproduce

From the workspace root, run the native suite, the loop seed sweep, check and lint. For network isolation, run the commands in `unshare -Urn sh` with `XDG_CACHE_HOME` set to a fresh directory outside the workspace. To reproduce a generated failure, replace `--seeds 0:1024` with `--seed` and the reported seed.

```sh
export BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1
blood test --engine native
blood test --engine native -k 'loop records generated program' --seeds 0:1024
blood check
blood lint
```

## What we explored

- The [faux model experiment](faux-model.md) already showed how an independent Blood service receives one ordered conversation per call. This experiment moves conversation assembly and event recording into Oil while calling that same service.
- [D25](../decisions/event-recovery.md) and [D26](../decisions/durable-facts.md) distinguish a committed intent from a received outcome. The append-failure tests reproduce that distinction for inference and program execution while the store lives.
- The [Blood effects guide](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/docs/guide/effects.md) documents wrapping services. The tests used wrappers to inspect the committed prefix at dispatch and to fail appends without adding a testing path to the loop.
- Blood 0.0.30’s local `blood guide testing` describes native seeded tests. Built-in `std.Tape` supplied generated inputs. The finite transition test uses explicit reference traces and the native runner.
