# Can one recorded run support recovery and a new eval?

Exploration on 2026-12-31 · [Q08](../questions.md#before-choosing-an-execution-model) · [Q31 and Q107–Q109](../questions.md#proving-it-works)

[D23](../decisions/eval-exporter.md) puts recording in a built-in eval exporter. Oil already has [one primary store and an array of exporters](../decisions/storage.md). Can we commit Astra’s run to SQLite, export those same logical records to a file and later evaluate Luna on another machine with no access to the original database?

## An eval exporter and a file loader

Illustrative pseudocode. Oil has no API or file format yet.

```text
storage = {
  primary: SQLite("agent.db"),
  exporters: [oil.eval.FileExporter("recordings/")]
}

# Later, in a separate process
recording = oil.eval.load("recordings/run-42.json")
trial = oil.eval.run(recording, model: Luna)
```

- **Write once through the runtime.** The loop commits its normal execution state. SQLite owns recovery. The exporter in [oil.eval](../decisions/eval-package.md) consumes committed Oil records through a public interface. The same exporter could work with a different primary store.
- **Make the file self-contained.** Include a format version, starting context, tool definitions, ordered turns, step requests and results, and the outcome. Resolve references to prior messages or stored results before publishing. Omit credentials and mark any missing inputs that limit replay. An export failure leaves the primary run intact.
- **Load as data.** The loader exposes the recorded run for inspection and replay. A new trial gets its own writable state. For a whole-task comparison, give Luna the starting inputs and reserve Astra’s subsequent steps for comparison or matching tool responses. Success checks can live in Blood alongside the file.

[D24](../decisions/run-history.md) requires enough history for on-demand export. A final checkpoint that says “complete” alone cannot supply the earlier inputs and results.

## A first check for later

Run a synthetic calendar lookup with a scripted model and no exporter. After completion, change the fixture from 6 pm to 7 pm and compact the active conversation. Export the original run on demand, then give a second process only the file and the eval code. Can it reconstruct the initial request, match the lookup, supply the recorded 6 pm result and check the final answer without the original SQLite database or a live calendar? Try a truncated file too. The loader should report the missing data before treating it as a complete run.

## Which parts should run again?

| Question | Starting point | What the harness does |
| --- | --- | --- |
| Can Oil recover Astra’s run? | Same run and primary store | Reuse committed work. Resume only what remains. A missing write receipt still needs [reconciliation](lost-receipt.md). |
| Can we reproduce a regression offline? | New isolated run | Use the [faux model](../decisions/faux-model.md) with recorded replies and match recorded tool interactions. Flag the first unexpected request. |
| Can Luna solve the same task? | New run with a fresh copy of the starting world | Give Luna the original inputs and tools. Let it make its own calls and grade the outcome. Keep Astra’s later messages and tool choices out of the prompt. |
| Can Luna take over at step three? | A chosen prefix and a matching snapshot of the world | Supply the prefix deliberately. Label the result as a continuation test. |

## The first place VCR breaks down

> Add milk and eggs if they’re missing.

The synthetic list starts with milk. Astra reads the list and adds eggs. Luna reads the list, adds eggs, then reads again to verify. The recorded first read would now be stale, even though the arguments match. A strict recording has no second read. Mark that trial as missing fixture coverage, never silently contact a live household, and keep that result separate from agent failure.

A [stateful grocery service](eval-dependencies.md) seeded before Astra’s run can answer both reads correctly. Fridgedoor can supply it through DI. Oil cannot infer arbitrary unobserved state from a trace. A read-only fixture may suffice for a fixed calendar lookup. Test each model from the same seed and check that only eggs were added. A model-generated call ID should correlate requests and results within its own run. Luna can use different IDs.

## What would a dependency need to provide?

This is a separate question for trials that need more than the recorded interactions. A file exporter can work without adding capture methods to dependencies.

Start with the application code that creates a fresh household for each trial. If it already accepts a reproducible seed, the recording can store that seed and the fixture version. For a household that has evolved over a long conversation, Fridgedoor could instead export the relevant state at the start of the run.

A possible interface, in pseudocode, for an optional adapter owned by Fridgedoor.

```text
seed = household.capture()
trialHousehold = household.fork(seed)
```

Capture produces an immutable starting point. Fork creates a new, isolated instance. Keep these operations in the host or eval harness, outside the tools available to the model. The normal grocery service still only needs its domain operations. An application can register one adapter for several services that share data. For example, meals, grocery lists and receipts should agree on which household revision they represent.

1. Before the run first reads household state, save the seed alongside the starting conversation. Give Astra its own copy for a controlled comparison.
2. For each new trial, fork the same seed, open a fresh Oil store and wire every household handler to that trial’s copy. A separate MCP server must point at the same isolated backend. A client wrapper alone can only capture exchanges.
3. On restart **within** a trial, reopen that trial’s current household and Oil store. Forking again would erase successful writes. Keep the seed and all other trials unchanged.

For a third-party MCP server with no export or sandbox support, declare the available coverage. Recorded responses can exercise a known path. A new path may need an application-supplied simulator. Never run missing writes against the original service. If a controlled trial depends on a service that cannot be isolated, report that limit before starting.

## Two identical lists, two different receipts

A parent approves adding eggs. The caller loses the response. At the point of interruption, both simulated households show eggs on the list.

| Household | What actually happened | What an exact retry should reveal |
| --- | --- | --- |
| A | Fridgedoor committed the request and saved its receipt. | Return the original receipt, even if the list changed later. |
| B | The request never arrived. Another member added eggs, changing the reviewed list. | Reject the stale weekly review and require a new review. |

A copy of the visible list cannot distinguish these cases. A trial starting **at the interruption** needs the corresponding review versions, receipt history and outstanding request in Oil. A trial starting **from the beginning** can instead use the original seed and inject the lost reply or the concurrent edit at the appropriate operation. Both test recovery. Only the second lets Luna make its own earlier choices.

For this later comparison, try the starting seed and fault injection. Compare a simple factory with a capture adapter once there is meaningful pre-existing state to preserve. Leave arbitrary mid-run forks open. Oil cannot assume that independent external services can all be captured at the same instant.

## What we explored

Source review on 2026-12-31. No implementation, recording or model trial has run.

- [D08](../decisions/storage.md) gives recovery to the primary store. [D12](../decisions/event-durability.md) explains how a subscriber can miss a committed result. A file exporter needs access to the saved records. [Pi’s session files](../explorations/storage.md#what-we-explored) are a precedent for portable history. Oil still needs to decide which execution records to keep.
- [Temporal’s History Service](https://github.com/temporalio/temporal/blob/25d19f4f8f413d5da929225259f457cbad122200/docs/architecture/history-service.md#L98-L119) maintains current state alongside event history. [Workflow replay](https://docs.temporal.io/workflows#how-workflow-replay-works) reconstructs workflow state by executing deterministic code against that history. Oil could reuse the recording for evals without first building a general replay engine.
- [VCR.py](https://vcrpy.readthedocs.io/en/latest/usage.html) demonstrates recording and replaying matched HTTP interactions. [Anthropic’s deployment replays](https://alignment.anthropic.com/training/evaluations/) illustrate the additional work needed to simulate an environment when a model takes another path.
- [Blood’s service wrappers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L21-L27) could record model and tool interactions. [Blood’s SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) could commit related local facts together. Oil would need to associate each interaction with its run and step and expose a recording through the [public runtime interface](../decisions/eval-package.md).
- [Fridgedoor’s weekly grocery contract](https://github.com/jer-k/fridgedoor/blob/27f2b9698df2c633056575653018c974cc132d73/docs/meal-groceries.md#L117-L135) distinguishes an exact retry from a stale review. This is why copying the visible list can lose behavior. [Blood’s service layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L11-L25) let the host supply implementations. Fridgedoor still needs to define which state recreates that behavior. Oil could coordinate the trial lifecycle through [oil.eval](../decisions/eval-package.md).

## A small comparison for later

Script both paths with the faux model. Interrupt the first run just after the successful write and its receipt are saved. Recover it and check for exactly one write. Then use the recording to start a separate trial with the extra read. Compare strict response matching with a fresh synthetic household. Verify that no trial mutates the original run or inherits its final grocery list.
