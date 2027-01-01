# What should Oil resume after a crash?

Exploration on 2026-12-31 · [Q104 and Q06–Q11](../questions.md#before-choosing-an-execution-model) · [Q44](../questions.md#storage)

> Add milk to our shopping list and tell me when soccer starts.

Suppose a parent is allowed to do both. The model submits one [Code Mode program](../decisions/code-mode.md) that calls two tools. Oil saves the response and distinguishes the two calls as the script makes them. The grocery service adds milk and Oil saves its receipt. The calendar lookup times out. Oil saves a retry for ten minutes later. Five minutes into the wait, the process dies.

## What the next process needs to know

| Saved evidence | What Oil can do |
| --- | --- |
| The original model response and both tool requests | Keep the model’s choices and match each result to its call. |
| The grocery receipt for the first call | Reuse the result. Leave the list alone. |
| The failed calendar attempt, retry deadline and remaining budget | Wait out the remaining delay. Recheck cancellation, permissions and limits, then retry only if still allowed. |
| Both tool results once the lookup succeeds | Complete the program and return its result to the model. |

The [host](../decisions/suspension-and-resumption.md) arranges the wakeup. The original process, stack and timer can all disappear. The recovered agent still owes the parent an answer.

## Two wakeups for one run

Proposal on 2027-01-01 · [Q10](../questions.md#before-choosing-an-execution-model)

At 6:10 pm a timer fires just as startup recovery finds the same overdue calendar retry. Both paths read the same pending step. Even if repeating the lookup is harmless, two loops could each ask the model to finish the turn and send the parent an answer.

The initial proposal gave each run an owner. After [comparing runtimes](agent-concurrency.md), we chose [one actor per agent](../decisions/agent-concurrency.md). Both wakeups reach the same scheduler. How to evaluate a late result remains open under Q10.

## Counting turns and steps

[D22](../decisions/execution-vocabulary.md) defines conversation, run, turn and step. The first turn contains three steps. One of them, the calendar lookup, takes two attempts. The final answer is a second turn in the same run. [Tracing across the restart](genai-tracing.md) remains open.

This example needs no decision about parallelism. Sequential calls can also leave a turn partly complete. A turn is useful for understanding the conversation, but “turn one is incomplete” alone cannot tell Oil which work to repeat.

## First design question

[D25](../decisions/event-recovery.md) now settles the recovery direction. The questions below motivated the comparison.

[Compare three recovery strategies](recovery-strategies.md) for this run at the same point in time.

Should Oil track each model call and each individual tool call as a recoverable step? A single checkpoint per turn could also work if it retains the status of each call. Saving only the completed turn would leave a gap when the process dies between tools.

Decide which facts must survive before choosing a representation. A step could be reconstructed from saved records or kept explicitly in a checkpoint. It need not correspond to a database row or a public API that application authors call. The [agent loop](../decisions/agent-loop.md) can still discover the next steps as the program requests tools.

## What we explored

Source review on 2026-12-31. No Oil experiment has run.

- [Pi Durable’s definitions](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L94-L101) distinguish runs and turns. A generation task owns individual tool tasks. Its [recovery test](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-tools-recovery.test.ts#L136-L198) opens the same SQLite database while one call is unfinished and, in one variant, its sibling has completed. Our proposed step is a way to discuss that behavior without adopting Pi’s task system.
- [Pi records intent before executing a tool](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L341). A [policy change test](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-tools-recovery.test.ts#L200-L227) checks that both the saved and current policies allow an interrupted call to rerun.
- [Blood’s scoped tasks](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md#L3-L16) can coordinate work in a running process. [SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) could save a result and a change to pending work together. Oil would supply the rules for reconstructing what should run next. We have yet to choose a storage backend.

## A check for later

Use the [faux model](../decisions/faux-model.md) and [fault injection](../decisions/eval-harness.md) to force this example. Reopen the same primary store with the same synthetic household. Check for one grocery write, two calendar attempts, no repeated first model request and a final model request containing the program’s combined result. Keep attempt counts outside the process under test.

Then move the crash earlier. The grocery service has committed but Oil has no receipt. Now even a separate step record may say only that the write was attempted. Follow [the lost receipt](lost-receipt.md) to ask what evidence the service must supply before Oil can safely repeat it.
