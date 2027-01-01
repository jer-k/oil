# D17 · Make suspension and resumption part of run control

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q94–Q95](../questions.md#suspension-and-resumption)

Oil can save pending work in the [primary store](storage.md) and release the process. A wait can end when a specified time arrives or when an external signal matches the pending work.

Oil records what it is waiting for. The host arranges wakeups. Before continuing, Oil checks [cancellation](cancellation.md), [remaining budget](execution-limits.md) and [current permissions](permissions.md). A wakeup alone grants no authority to act.

## What belongs above the loop

“Retry the calendar lookup in ten minutes” resumes existing work. “Plan dinners every Sunday” is a standing instruction. A higher layer decides when to start each week's work and how to handle missed Sundays. The loop can support the first case without knowing how recurring schedules work.

The [pending grocery approval scenario](../scenarios/pending-grocery-approval.md) remains open. Fridgedoor could suspend a run or save the proposal and finish that run.

## What we explored

Source review on 2026-12-30. The [local host decision](local-host.md) followed on 2027-01-01. The storage format remains open.

- [Pi Durable's parked tools](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L398-L403) can wait for signals or a deadline and use saved progress on wake. [Cloudflare's PiHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/pi/harness.ts#L304-L319) uses a lifecycle job to wake a Durable Object after eviction.
- [Blood's task and clock support](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md#L3-L8) gives us virtual time in VM tests. An in-process timer would be simpler but would disappear on restart. Saving the wait means coordinating the store and the host. Revisit that boundary if a host cannot discover a saved wait after a crash.

## A comparison for implementation

Schedule a [safe calendar retry](retry-policies.md) ten minutes out. Stop the process after five minutes and reopen the store. Check that the remaining delay and consumed attempts survive. Repeat with a cancellation during the wait and with a duplicate wakeup. For a signal-based wait, deliver the matching signal before and after a restart. Record which work actually ran.
