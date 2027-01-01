# What should Stop cancel?

Exploration from 2026-12-30 · [Q83–Q84, Q86–Q87 and Q89–Q91](../questions.md#cancellation) · Source review only. [D14](../decisions/cancellation.md) records the agreed principles.

Fridgedoor has [one long-lived agent and one thread](../decisions/agent-lifetimes.md). On Sunday it proposes dinners and asks for grocery approval. A parent then asks “What chores are due tomorrow?” in the same thread.

If the agent can answer while approval is pending, what does Stop mean during the chore lookup? One option is to stop just the lookup, leaving the proposal and next Sunday’s schedule intact. This requires identifying the work being stopped. The parent never has to pick a thread.

The [full exchange and two possible designs](../scenarios/pending-grocery-approval.md) are deferred for comparison. Either design needs to match an approval to the right proposal.

## What we explored

- [Cloudflare's PiHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/pi/harness.ts#L1163-L1183) lets a caller stop waiting without stopping work. Cancelling a queued operation withdraws it. Once it joins a run, the same command can abort the whole run. A session abort also withdraws queued inputs by default and returns them to the caller.
- [Pi Durable's cancellation test](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-cancellation-barrier.test.ts#L54-L107) holds a child task's cancellation write open. Once the parent's stop request is durable, the child cannot advance to its next phase even during that gap. Try the same race with a late grocery approval.
- [Blood's task primitives](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md#L10-L26) include cancellation tokens and scoped tasks. A token can wake some blocked operations. Oil would need a stored record for an approved stop to survive a restart or reach work suspended for days.
- [Blood's MCP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/client/client.blood#L441-L483) drops an unsent request or queues a cancellation notification for a sent tool request. Its return value tells us whether the request was pending locally. The [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/cancellation) allows a receiver to ignore cancellation if work already finished or cannot be stopped.

## Questions for implementation

- **Target and authority (Q83, Q89–Q90).** A parent taps Stop on this Sunday’s plan. By the time the request arrives, the agent has finished and started a chore lookup. What identifies the work the parent saw? Would a second tap or a request from a different household member change the result?
- **Acknowledgement and recovery (Q84, Q91).** What must be saved before the caller sees “Stopping” or “Stopped”? If a write outlives the run, how does a late receipt reach the caller?
- **Related work (Q86–Q87).** Which child tasks, retries and queued inputs belong to the cancelled run? Which should still be available to the application?

The choice between a suspended run and a saved proposal remains [deferred](../scenarios/pending-grocery-approval.md).

## One possible implementation to test

Give Stop a run ID. Keep detaching a client, withdrawing a queued input and clearing the input queue separate. Treat steering as part of its target run. Preserve independent follow-ups by default. That avoids losing a separate request but can surprise a user who expects the thread to go quiet. A follow-up like “Add those ingredients” may depend on a cancelled plan. Should the application mark that dependency or hold the queue for review?

Distinguish **stop requested** from **run stopped**. One possible contract is to save the request before acknowledging it, prevent further dispatch, signal active work and record what happened. The [event durability rule](../decisions/event-durability.md) would apply to both transitions. Deciding whether to wait for an unresponsive tool remains open.

## A comparison to try later

Use a scripted grocery service and repeat each case across a restart.

| Stop arrives | What to check |
| --- | --- |
| Waiting for approval | Deliver approval after the stop commits. Did the handler run? |
| The write was sent but no receipt arrived | Does Oil preserve the [uncertain outcome](lost-receipt.md) without repeating the write? |
| The service already confirmed the write | Can the parent see that milk was added even though dinner planning stopped? |

Also close the client without pressing Stop, repeat the cancel request and deliver an old Stop after the next run begins. Compare the targeted run, follow-up queue and standing Sunday schedule.
