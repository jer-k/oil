# The lost grocery receipt

**Proposed experiment.** No design has been selected and no code has run. This is a way to investigate [Q01–Q05](../questions.md).

## The puzzle

A parent approves adding one carton of milk to a list. Oil records the intent. The next thing Oil knows, the process has restarted. Its last record says “pending.”

| What happened before the crash | What Oil sees on restart | What the household sees |
| --- | --- | --- |
| The request never reached the tool | Pending | No new milk |
| The tool committed the write and its reply was lost | Pending | One new milk |
| Oil saved the receipt before the crash | Completed with receipt | One new milk |

The first two rows look identical to Oil. Retrying blindly risks adding milk twice. Skipping blindly risks leaving it off the list. Seeing “milk” on the list doesn't tell us who added it. Another person could have added their own carton.

[Threads’ recovery tests](threads.md#what-the-tests-demonstrated) count lookups, dispatches and new external changes separately. The [Blood exercise](threads.md#one-blood-exercise-to-consider) varies the strength of a receipt lookup.

## A candidate experiment

Give a tiny fake grocery service its own state, separate from Oil's records. Start with a single approved request. No model, scheduler or network is needed to pose the question.

1. Run the same request in each row. Discard the running agent's memory at the specified point. Preserve the grocery service and only the records Oil actually saved.
2. Try a tool that accepts every write and cannot look up past requests. Record what Oil can honestly report and when a human would have to check.
3. Repeat with a tool that commits the change and a receipt together, keyed by a stable request ID. Resending the same ID and arguments returns that receipt. A changed payload under that ID conflicts.
4. Send a second intentional request for milk. Check that recovery hasn't prevented a legitimate second purchase.

For every run, inspect the request IDs, attempts, actual list items, retained receipt and user-visible outcome. Count the external changes separately from the number of attempts. Record whether the runtime has enough evidence to claim completion.

A memory-only simulation can test the logic. A later process-kill test with independent persistent stores would be needed to demonstrate recovery across a real restart.

## Why this maps to Fridgedoor

The existing `dinners_commit_week_groceries` operation preserves a receipt for an exact retry. The original request ID, destination, review version, start date and both ordered ID arrays matter. A fresh ID can mean a new write. A stale review calls for a fresh review and confirmation. A missing reply alone doesn't establish that the review was stale.

This contract belongs to one operation. Check what other tools actually promise before generalizing. See the [Fridgedoor references](../project.md#what-already-exists).

## What to bring back

Write down the smallest guarantee we could demonstrate for each tool, a failure the design could not resolve on its own, and what evidence it lacked. Use that result to decide whether the next experiment needs persistence, an execution history or a better tool contract.
