# How does Oil know what to do next?

Exploration on 2026-12-31 · [Q08, Q11 and Q104](../questions.md#before-choosing-an-execution-model) · [Q44](../questions.md#storage)

A parent asks Fridgedoor to [add milk and check the soccer schedule](durable-execution.md). One model response requests both tools. Oil saves the grocery receipt. At 6:00 pm the calendar lookup times out. Oil schedules a retry for 6:10 pm and the process dies at 6:05 pm.

When Oil reopens at 6:07 pm, how does it know to wait three minutes, retry only the calendar lookup and give both results to the model?

## Three ideas that can work together

Event sourcing asks which facts are authoritative. Checkpointing asks which state to save for a quick restart. Deterministic replay asks how to reconstruct the coordinating code’s state. [Temporal and the Astra-to-Luna example](run-recordings.md) illustrate where the same history can serve more than one purpose.

### Load a checkpoint

Save enough current state to decide the next action. Here is one possible view of the primary store at the crash. The labels are illustrative. The records could refer to saved conversation entries instead of copying them.

```text
Run R  ·  turn 1  ·  waiting for calendar
  Inference M   complete   response A requested G and C
  Groceries G   complete   receipt B saved
  Calendar C    waiting    1 attempt spent, retry due at 6:10 pm
```

The new process reads this state and waits until 6:10 pm. Before dispatch, check [cancellation, current permissions and remaining budget](../decisions/suspension-and-resumption.md). A checkpoint can be small even for a long conversation. If we only retain the latest state, we may lose the reasons earlier attempts failed.

### Rebuild state from events

Make the ordered facts in the primary store authoritative. A simplified history for the same run could read as follows.

```text
Run R accepted
Model response A saved with calls G and C
Grocery write G authorized and prepared
Grocery write G completed with receipt B
Calendar lookup C started, attempt 1
Calendar lookup C timed out, retry due at 6:10 pm
```

On restart, apply these records in order to rebuild the checkpoint shown above. Applying the grocery completion updates local state without calling the grocery service. This retains the explanation for the current state. Oil would need to keep old event formats readable and could cache snapshots to shorten reconstruction.

This extends [D12](../decisions/event-durability.md). A subscriber can miss a notification. Recovery reads the complete set of relevant facts from the primary store.

### Replay the coordinating code

Run the loop’s decision logic again against recorded outcomes. When it reaches the first inference, return response A from history. When it reaches G, supply receipt B. At C, replay the timeout and encounter the existing timer. Only after the timer fires and the checks pass is there new work to execute.

The model can remain nondeterministic because the loop receives the saved response. The coordinating code must still match prior operations to their results. Changes to ordering, clocks, random IDs and deployed code need explicit handling. A second intentional request for milk must never match the first merely because its arguments look the same.

A checkpoint can be authoritative or a shortcut derived from history. Recording prior results for [VCR-style evals](run-recordings.md) works with either approach.

## What should we save first?

A proposal for discussion, independent of the database schema.

| Boundary | Facts to commit together in Oil’s primary store |
| --- | --- |
| Model requests tools | Save the completed response, the requested calls and their IDs, and which calls remain pending. |
| Before tool dispatch | Record the intended operation, exact approved arguments or a durable reference, attempt and any stable request key. Distinguish a requested call from one that may have run. |
| Tool completes | Save the result or receipt against the matching call and mark it complete. When all calls are resolved, the next inference can proceed. |
| Retry scheduled | Save the failure, consumed attempt, remaining budget information and absolute wake time. |
| Final answer | Save the answer and the run’s terminal outcome. |

Commit related local changes together. Keep network calls outside that transaction. Publish [durable events](../decisions/event-durability.md) after commit. This gives us independent recovery of each step even if one checkpoint holds all the calls in a turn.

**Move the crash earlier.** If the service added milk but Oil never received the receipt, all three approaches may know only that G was attempted. The [lost receipt](lost-receipt.md) needs a tool contract that allows reconciliation or a safe retry. Otherwise preserve the uncertainty. Never infer success from a missing failure.

## What we explored

Source review on 2026-12-31. No Oil implementation or recovery test has run.

- [Pi Durable’s generation code](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/generation.ts#L1223-L1250) commits the assistant response, tool tasks or pending call IDs, and a waiting checkpoint together. Its [tool code](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/tool.ts#L223-L236) commits intent before execution. On [recovery](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/tool.ts#L274-L302), both saved and current policies must allow a rerun.
- [LangGraph’s pending writes](https://docs.langchain.com/oss/javascript/langgraph/checkpointers) preserve successful work when another node in the same group fails. That separates how often a full checkpoint is taken from how much completed work survives.
- [Microsoft’s event sourcing guide](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) explains rebuilding state and the costs of maintaining historical schemas. [Azure Durable Task](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-orchestrations) combines event history with deterministic replay of the coordinating function.
- [Blood’s SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) could commit a tool result and progress together. [SQLite batches](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L170-L172) alone can leave partial writes. Oil still needs to decide which changes belong together behind its [replaceable primary store](../decisions/storage.md).

## Decision and a check for later

[D25](../decisions/event-recovery.md) selects rebuilding state from events. We initially proposed maintaining an authoritative checkpoint alongside the history. Once [D24](../decisions/run-history.md) required the history for later exports, the simpler starting point was to derive both the conversation and execution state from it.

Try two histories with identical messages. In one, the calendar call has just been requested. In the other, it timed out and a retry is scheduled for 6:10 pm. At 6:07 pm, only the first call should be eligible for immediate dispatch. Rebuild both histories twice with no subscribers. Verify that reconstruction itself makes zero external calls and consumes no attempts. Then run the [interrupted lookup test](durable-execution.md#a-check-for-later).
