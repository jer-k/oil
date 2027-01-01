# One active loop per agent

Adopted in [D30](../decisions/agent-concurrency.md) on 2027-01-01 · [Q10–Q11](../questions.md#before-choosing-an-execution-model) · [Q16](../questions.md#building-the-first-model-and-tool-loop)

[Oil already pairs one agent with one conversation](../decisions/agent-lifetimes.md). What if the host routes all work for that identity to one live instance at a time? Oil could serialize decisions within the instance and leave coordination between machines to the host. A local host could start with one process. A Cloudflare host could use one Durable Object per agent.

## Two wakeups, one scheduler

Take the [6:10 pm calendar retry](durable-execution.md#two-wakeups-for-one-run). Startup recovery and the alarm both ask the same instance to check for due work. It records the attempt and marks it in flight before yielding to the calendar service. The second check sees no retry to start. After a crash the replacement instance [rebuilds from history](../decisions/event-recovery.md) and applies the [interrupted call rules](../decisions/tool-call-identity.md).

This simplifies the original two-worker scenario. The host must keep two independent writers from opening the same agent. Oil still needs to handle a repeated wakeup, cancellation or late result in the same instance. Serial execution alone would happily run the same instruction twice.

## While the agent is busy

A parent asks for dinner plans. While the calendar request is in flight, the parent writes again.

- “Soccer was cancelled.” Accept a steer for the current run.
- “What chores are due tomorrow?” Queue a follow-up for the next run.
- “Stop.” Signal cancellation promptly, even if the calendar service is slow.

These are [existing controls](../decisions/message-handling.md). One loop decides how to use the results. Independent tool calls could still overlap. A slow operation can delay follow-ups. Whether an approval that takes days should keep the conversation busy remains [deferred](../scenarios/pending-grocery-approval.md).

## What we explored

Source review on 2027-01-01. No runtime tests were run for this comparison.

- [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/) provide an addressable, single-threaded instance. [Input gates](https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/#understand-how-input-and-output-gates-work) protect local storage operations by default. Another request can enter during an external fetch. Blocking the object for a model call would also delay Stop.
- [Pi Durable assumes one writer per store](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L1093). Its [Durable Object example](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L166-L199) calls the same [idempotent resume method](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/scheduler.ts#L529-L538) from startup and an alarm. The [scheduler](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/scheduler.ts#L310-L313) serializes task transitions while handlers do their work independently.
- [Pi’s inbox test](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-inbox.test.ts#L214-L241) places steering after tools and holds follow-ups until the run ends. [Cloudflare’s Pi harness](https://developers.cloudflare.com/agents/harnesses/pi/#tools-that-wait) keeps the session busy while a tool waits, even when the object can hibernate.
- [Restate agents](https://docs.restate.dev/harness/agents) use one exclusive writer per conversation key. [Shared handlers](https://docs.restate.dev/harness/steering) can signal that writer while it works. [Orleans](https://learn.microsoft.com/en-us/dotnet/orleans/grains/request-scheduling) normally finishes a whole request before starting the next, with explicit options for interleaving.
- [Blood’s concurrency guide](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/concurrency.md#L3-L16) describes native tasks and inline WebAssembly execution. A local host could use a [channel](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/concurrency.md#L39-L49) with one consumer. On WebAssembly a blocking receive can prevent the producer from running. Keep the scheduling rule independent of the host’s wakeup mechanism.

Revisit [worker ownership checks](threads.md#follow-one-interrupted-write) if Oil needs hosts where multiple processes can advance the same agent independently.
