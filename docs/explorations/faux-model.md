# Can the same caller use two model providers?

Experiment on 2027-01-01 · [Issue #3](https://github.com/jer-k/oil/issues/3) · [D07](../decisions/model-provider.md) · [D19](../decisions/faux-model.md) · [Q14](../questions.md#building-the-first-model-and-tool-loop)

## Setup and expectation

Use [Blood 0.0.30](blood-workspace.md#setup) and a synthetic household calendar. Expect one inference to return a Code Mode program and a second inference to return a final answer. The caller uses the original conversation, appends the program request and supplies a fixture result carrying the same call ID. An independent calendar layer should work with the same caller through `Model`.

## Observed behavior

All five [native examples](../../agent/model_tests.blood) passed with a fresh cache and only loopback available. The faux model recorded the original messages on the first call and the expanded conversation with one matching result on the second. A scripted failure with the message `"ScriptExhausted"` returned `Provider("ScriptExhausted")` and consumed one entry. Repeating the same input reached the next answer. An empty script and repeated calls past the last entry returned the typed `ScriptExhausted` error and recorded every request. Nested installations maintained independent scripts and request logs. The same caller worked with the faux and calendar layers. The examples also passed from a disposable `oil.eval` consumer using qualified public references and its own calendar layer.

## Generated scripts and requests

The [seeded property test](../../agent/faux_model_tests.blood) draws scripts of up to eight entries and independently draws up to twelve calls. Scripts mix answers, programs with call IDs and provider failures. Calls draw from three transcripts, including an empty transcript, so the same input can recur at different script positions. After each call the test checks the outcome against the original script, the remaining entry count and the exact ordered request snapshots so far.

The normal native run passed all five examples and the property at seeds 0 through 7, both in the workspace and in the disposable `oil.eval` consumer. Those seeds include an empty script with calls, a partially consumed script and repeated calls past exhaustion. The separate sweep passed all 1,024 seeds. Three temporary changes each failed the property at seed 1. The test caught skipping a script entry, omitting exhausted calls from the log and keeping the remaining count fixed. These are sampled results for bounded sequential calls.

Reproduce the checked-in tests and workspace checks from the repository root. To repeat the network isolation, use `unshare -Urn` with a fresh `XDG_CACHE_HOME` outside the checkout.

```sh
BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1 blood test --engine native
BLOOD_OFFLINE=1 blood check
BLOOD_OFFLINE=1 blood lint
```

Run the larger sweep or replace `42` with the seed reported for a failure.

```sh
BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1 \
    blood test --engine native -k 'faux model follows generated' --seeds 0:1024
BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1 \
    blood test --engine native -k 'faux model follows generated' --seed 42
```

## Tradeoffs and limits

`Model.infer` borrows ordered messages and returns one answer or program, with a typed failure path. Applications install `Model.Faux` with a sequence of `Result<ModelResponse, str>` outcomes. The layer turns error text into `ModelError.Provider` and reserves `ScriptExhausted` for calls past the last entry. Its companion `FauxModel` service exposes owned request snapshots and the remaining count. Keeping a full snapshot per inference costs memory, but lets a test see exactly what the caller sent even after its conversation grows. Advancing on every attempt makes a provider failure followed by success possible with identical input. Response factories and script state across restarts remain open under [Q98](eval-dependencies.md#one-retry-across-a-restart).

The program source and result are text for this experiment. Language and tool bindings remain open under [Q116](../questions.md#building-the-first-model-and-tool-loop), as do live response items and provider error detail under Q14. [Issue #4](https://github.com/jer-k/oil/issues/4) can now test recording the intent, running the executor double and supplying the matching result through the loop.

## What we explored

- The [Blood effects guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L9-L36) and the installed `std.sys.Clock.Test` source showed how a layer can supply both a service and a companion for test inspection. [Oil's faux layer](../../agent/faux_model.blood) applies that pattern to script and request state.
- The earlier [Type O and Pi source review](../decisions/faux-model.md#what-we-explored) identified two ways to advance a script. Oil's provider failure test verifies Pi's per-request behavior locally, including retries with unchanged messages.
- The [soccer scenario](../decisions/agent-loop.md#what-remains-open) gave us a concrete request/result pair for the [model boundary](../../agent/model.blood). The direct test supplies the result by hand. Ordering around the store and executor belongs to the loop experiment.
- Blood 0.0.30's local `blood guide testing` documents native runs with a seed parameter. The property constructs `std.tape.fresh(seed)` inside the test so the usual native command exercises generated cases with the standard library alone.
