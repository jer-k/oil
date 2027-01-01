# D30 · One active loop per agent

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q10](../questions.md#before-choosing-an-execution-model) · [Q16](../questions.md#building-the-first-model-and-tool-loop)

Each [agent](agent-lifetimes.md) is a single-threaded actor. The host guarantees at most one live instance for that identity at a time. Oil serializes state transitions through one active loop per agent. Different agents can run concurrently.

While a model or tool request is in flight, the actor can accept [steering, follow-ups](message-handling.md) and [cancellation](cancellation.md). Independent tools may run concurrently within a turn. The loop decides how their results advance the conversation. Which calls qualify remains open. [D33](executor-recovery.md#parallel-calls-on-restart) covers the order already observed by a script.

If startup and an alarm both discover the same [calendar retry](../explorations/agent-concurrency.md#two-wakeups-one-scheduler), each asks the same actor to check for due work. Once it starts the attempt, the second wakeup finds no retry due. After a crash, the replacement instance [rebuilds from committed events](event-recovery.md).

Giving workers ownership of individual runs could distribute one agent’s work across machines. It would also require coordinating writes to the same conversation. We accept that slow runs can delay follow-ups and leave exclusive routing to the host. Revisit if a host needs multiple independent writers for one agent. The [pending approval scenario](../scenarios/pending-grocery-approval.md) remains deferred.

## What we explored

Source review on 2027-01-01. No Oil runtime test.

- [Cloudflare’s input gates](https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/#understand-how-input-and-output-gates-work) allow other requests to arrive during an external fetch. Oil must keep those requests from starting competing loops.
- [Pi Durable’s scheduler](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/scheduler.ts#L310-L313) serializes transitions and runs handlers separately. Its [resume method](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/scheduler.ts#L529-L538) tolerates repeated wakeups.
- [Blood’s concurrency guide](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/concurrency.md#L3-L16) describes different native and WebAssembly task behavior. The [runtime comparison](../explorations/agent-concurrency.md) leaves the host free to choose how it schedules the actor.
