# What can change a run while it is working?

Exploration from 2026-12-30 · [Run control questions](../questions.md#run-control) · Source and documentation review only. See [D13](../decisions/message-handling.md) for message handling and [D14](../decisions/cancellation.md) for cancellation.

A parent asks Fridgedoor to plan dinner before soccer. While the calendar lookup runs, they send another message. These requests call for different behavior.

| Parent's intent | Example | Possible control |
| --- | --- | --- |
| Correct the active task | “Soccer was cancelled. Take your time.” | Steer the next model call. |
| Add a separate task | “After that, check tomorrow's chores.” | Queue a follow-up. |
| Stop work | “Cancel dinner planning.” | Cancel the active run and report what already happened. |
| Leave the app | Close the phone. | Stop watching or waiting while the agent continues. |

The words illustrate intent. The application chooses whether to steer or queue a follow-up. We haven't decided how Fridgedoor should interpret an ordinary chat message.

## What we explored

### Pi core gives the caller control over the next turn

[Pi's Agent](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent.ts#L312-L365) has separate steering and follow-up queues, plus an abort signal. A [second prompt while busy](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent.ts#L382-L404) is rejected. In the [loop](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L275-L329), the current batch of tools finishes before the loop checks for steering. It checks for follow-ups when it would otherwise stop. A `finishTurn` decision can explicitly end or extend the loop.

This matters for writes. “Leave milk off the list” can steer the next model call even if an earlier call has already added milk. Cancellation can signal a running tool to stop. Neither establishes what the grocery service did. See the [lost receipt](lost-receipt.md).

### Pi Durable remembers the work

- **New input.** The [conversation inbox](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L640-L674) defaults to a follow-up that starts another run after an answer. A caller can steer instead or reject the input while busy. Queued work can outlive the process. [After a failure](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L265-L271), the default is to hold queued inputs until more input arrives.
- **Stop or pause.** [Aborting a conversation](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L917-L919) withdraws queued inputs by default, with an option to keep individual inputs. An [approval gate](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L793-L823) can park a tool before execution and repeat its checks when woken. That fits [Oil's two permission checks](../decisions/permissions.md).
- **Retry or recover.** An [interrupted model request](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L265-L269) consumes an attempt. An [interrupted tool](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L339-L343) reruns automatically only if marked safe to replay. Otherwise the model receives an interruption error.
- **Limit or continue.** [`maxTurns`](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L505-L515) counts tool rounds and defaults to unlimited. The last allowed round still runs its tools. At the cap the run ends unanswered with `turn_limit`. A restart preserves the count. An explicit [continue](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L674-L686) starts a fresh run with a fresh allowance. An outer loop that automatically continues could defeat the cap.

### Cloudflare separates the host from the loop

[PiHarness](https://developers.cloudflare.com/agents/harnesses/pi/) uses Pi Durable's controls. [The host](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/pi/harness.ts#L304-L319) provides Durable Object SQLite storage and schedules a wakeup so Pi can recover after eviction. The [session API](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/pi/harness.ts#L1147-L1183) makes several distinctions worth keeping. Aborting a wait detaches the caller. Aborting a queued operation withdraws it. Once that operation joins a run, aborting it stops the whole run. Aborting the session also handles queued inputs.

Other Cloudflare APIs make different choices.

- [AIChatAgent](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/index.ts#L514-L531) queues overlapping chat submissions by default. It can instead keep the latest, merge messages, drop submissions or debounce them. These policies apply to new chat submissions. Approvals and tool continuations follow their own rules. It supports [request cancellation](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/index.ts#L1239-L1259) and an optional [stream inactivity timeout](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/index.ts#L309-L338). A steady trickle of chunks can keep a stream alive past any desired overall deadline.
- The experimental [ThinkHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/types.ts#L85-L100) queues follow-ups and rejects steering. Its [`maxSteps`](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/types.ts#L809-L826) counts model calls, defaulting to ten. It also allows the last call's tools to run. [Interruption handling](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/types.ts#L250-L284) has a separate recovery budget and defaults to reporting interrupted tool calls unless a tool opts into reruns.

### What Blood already offers

The community [agent-toolkit services](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood#L84-L107) separate message queues from cooperative cancellation. The [loop](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/loop.blood#L1073-L1098) checks steering and follow-ups at different points. Oil could exercise these boundaries with injected services. We still need to choose how controls target work within one thread, which requests survive a restart and when to check for cancellation before dispatching a write.

## Execution limits

[D15](../decisions/execution-limits.md) records the agreed principles. The application sets bounds on a run. The loop enforces them even with no subscribers, carries usage across restarts and tells the caller which limit ended the run.

Suppose the agent keeps checking the calendar for a game that was cancelled. If it has used four of five allowed lookups when the process dies, it has one left when it resumes. The five lookups are illustrative. [Pi Durable](#pi-durable-remembers-the-work) counts tool rounds and [ThinkHarness](#cloudflare-separates-the-host-from-the-loop) counts model calls. A round can include several lookups, so the unit matters. Defer exact counters, default values and how to account for retries and time spent waiting until we can test them.

## Retry policies

[D16](../decisions/retry-policies.md) records the global and per-tool policies. A tool must explicitly declare when repeating a call is safe. Attempts stay bounded across restarts and respect [cancellation](../decisions/cancellation.md).

A calendar lookup that times out is a candidate for retry. If the grocery service times out after receiving a write, the milk might already be on the list. Can the tool find the [original receipt](lost-receipt.md) or guarantee that repeating the same request cannot add milk twice? Compare [Pi Durable's explicit replay policy](#pi-durable-remembers-the-work) and [ThinkHarness's interrupted tool handling](#cloudflare-separates-the-host-from-the-loop). Leave exact retry counts, delays and provider coordination for implementation.

## Suspension and resumption

[D17](../decisions/suspension-and-resumption.md) makes durable waits part of run control. Oil saves pending work and the host arranges wakeups for deadlines and external signals. Recurring schedules belong above the loop.

Suppose the next calendar retry is due in ten minutes. Restart the process halfway through the wait. Can the host find the pending work and wake Oil at the right time? What if the user cancelled during that interval?

[Pi Durable's parked tools](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L398-L403) and [Cloudflare's wakeup handling](#cloudflare-separates-the-host-from-the-loop) illustrate this division. The [grocery approval scenario](../scenarios/pending-grocery-approval.md) stays open. Supporting durable waits leaves Fridgedoor free to choose whether a particular approval should suspend a run.

## A comparison to try later

Hold a scripted calendar lookup open. In separate trials, submit a correction, queue a follow-up, cancel the run or disconnect the client. Release the lookup and inspect the next model input, run identity and actual tool calls. Repeat with a restart after accepting the control. Compare the outcomes to the [saved transitions](../decisions/event-durability.md) even with no [subscribers](../decisions/events.md).

Then stage a grocery write. Stop once before dispatch and once after the remote service accepts it. What can Oil truthfully report in each case? Check the grocery list as well as the agent's final answer.
