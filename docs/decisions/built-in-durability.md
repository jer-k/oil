# D36 · Build durability into every agent loop

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q37](../questions.md#composing-an-agent) · [Q46](../questions.md#storage)

Every Oil agent records execution through one [primary store](storage.md). The loop follows the same [commit rules](durable-facts.md) for a one-off answer, an eval and a long-lived agent. Applications choose how long the history survives by supplying the store.

- **In memory.** Oil can inspect and rebuild a run while the store lives. Losing the process loses that history and any pending waits.
- **Persistent storage.** A host can reopen the store after a restart, rebuild from committed events and [rediscover pending work](local-host.md). SQLite is our first local persistent store.

For example, before the faux model receives a request, its intent should already be in the in-memory store. After the model replies, the test can inspect the recorded outcome. The same ordering applies to a live model with SQLite. Only a restart test against persistent storage can demonstrate recovery after process loss.

A loop that skips recording would save work on short conversations. It would also let offline tests bypass the ordering rules that matter during recovery. We accept recording overhead even for a single answer. Revisit that cost if it becomes significant in a measured workload.

## What we explored

Design review on 2027-01-01. No Oil runtime test has run.

- [Cloudflare’s capabilities](https://developers.cloudflare.com/agents/runtime/capabilities/#how-capabilities-run) share lifecycle services. In [our composition example](../explorations/composable-agents.md#what-we-explored), a one-off planner and a weekly planner both need to preserve pending work. Recurrence can be a separate choice.
- [Blood’s services and layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L9-L24) let the application supply implementations. Oil still needs to define the store interface and test that both stores preserve the same ordering.
