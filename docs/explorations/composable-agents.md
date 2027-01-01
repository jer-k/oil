# How should an application assemble an agent?

Research from 2026-12-30 · [Q37–Q39](../questions.md#composing-an-agent) · See [D36](../decisions/built-in-durability.md) and [D37](../decisions/agent-composition.md) for the subsequent decisions. No code tested.

Consider two requests to the Fridgedoor assistant.

> Plan dinners for this week. Wait for my approval before adding groceries.

> Every Sunday, plan dinners for the coming week. Wait for my approval before adding groceries.

Both plans could be waiting when the process dies. Only the second needs to start another plan next Sunday. Can the application reuse the whole approval and recovery path and add just the recurring trigger?

## What Matt Carey changed in Cloudflare Agents

The [original refactor](https://github.com/cloudflare/agents/pull/2133) let a plain Durable Object use the same lifecycle as the SDK's `Agent`. In the [design history](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/design/rfc-durable-object-lifecycle.md), an earlier extraction still needed a large private interface to `Agent`. The test of independence was whether someone could use the MCP client in an existing Durable Object.

Cloudflare calls the pieces [capabilities](https://developers.cloudflare.com/agents/runtime/capabilities/). Given two constructed fields, this is the entire installation step in the object.

```ts
readonly lifecycle = Lifecycle.install(this)
  .use(this.mcp)
  .use(this.scheduler);
```

- **The application chooses the pieces before startup.** A plain object can install just those two. The [SDK's Agent class](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/index.ts#L1273-L1285) installs a larger bundle. Even the model loop can be optional. [ThinkHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/harness.ts#L1629-L1635) can accept an existing Tasks instance or compose its own.
- **Lifecycle coordinates the shared resources.** It starts capabilities, dispatches events and uses one alarm to wake the object for jobs in a durable queue. A scheduled dinner and a retry can both be pending without overwriting each other's alarm.
- **Each feature knows how to resume its work.** A [capability with a stable ID](https://developers.cloudflare.com/agents/runtime/capabilities/build-a-capability/) can save its own progress and receive jobs addressed to it. A simple request hook can participate without any of that machinery.

The [November design proposal](https://github.com/cloudflare/agents/pull/2934) pushed that separation into the SDK itself. The most instructive change for Oil came a day after Carey [added Approvals](https://github.com/cloudflare/agents/pull/2937). He [moved approvals onto Tasks](https://github.com/cloudflare/agents/pull/3045) because both maintained their own tables, jobs and recovery logic. Callers could still approve or reject a proposal. Underneath, the decision became a waiting task.

That gives us a useful distinction. The [six behaviors we want](../project.md#agent-lifetimes) can be visible to an application even if several share one implementation. Suspension could be a state of a durable run. Concurrency could be a rule about which runs may proceed together. A stored approval alone still can't resolve the [lost grocery receipt](lost-receipt.md).

## How this could fit Blood

Blood's [effects guide](https://github.com/anomalyco/blood/blob/acd59bd8727ede957f869a45066927f810c8feb5/docs/guide/effects.md#L11-L47) puts a constraint on a literal translation. Trait methods can't declare `needs`, and a stored function value can't carry ambient services. That matters if we want to save a series of callbacks that each call a different service.

| Question | Candidate mechanism | Fridgedoor example |
| --- | --- | --- |
| What should happen given these facts? | A pure function, or a trait if policies vary | Given the approved basket and the current basket, decide whether to ask again. |
| Which operations does a behavior require? | A function declaring services in `needs` | Planning once needs no recurring schedule. Setting up a weekly plan needs scheduling. |
| Which implementations fulfill those requirements? | Layers wired with `provide` | Use a fixed clock and scripted grocery service in an eval. |
| What work is due after a restart? | Oil routes a stored ID to an installed handler | Resume the pending plan when the parent replies. Leave next Sunday's trigger intact. |

One design to try on paper is to give the two requests separate entry points. The weekly handler calls the same one-off planner. Fridgedoor can then assemble a version without scheduling, and Blood can check that its entry points have their required services. Separately, the application decides who may create a schedule in a particular household.

## A test for the boundary

Deploy a version without scheduling while a plan awaits approval and next Sunday's job is already stored. Can the parent still approve this week's plan? What should happen to the pending trigger?

Cloudflare's [job driver](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/lifecycle/job-driver.ts#L637-L648) keeps a job whose owner is missing and [checks again later](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/lifecycle/job-driver.ts#L943-L964). That helps with a rollback. A household deliberately cancelling the standing instruction calls for different behavior. Compare the two cases before choosing how Oil identifies and retires work.

[D04](../decisions/agent-lifetimes.md) gives the long-lived household agent one thread. [Q06](../questions.md#before-choosing-an-execution-model) asks how to identify individual runs within it.

## What we explored

Revisited on 2027-01-01 after [D35](../decisions/upgrades.md). [D37](../decisions/agent-composition.md) adopts native Blood wiring first. The exact API and optional features remain open.

[Cloudflare's capabilities](https://developers.cloudflare.com/agents/runtime/capabilities/#how-capabilities-run) share startup and wakeups. [Blood's services and layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L9-L36) give Oil a way to supply dependencies directly. Try separating three choices before designing an installation API.

- **What does every run do?** Keep the loop callable on its own. Give it a model and a primary store. Tool use goes through Code Mode and the same permission checks in every configuration. Keep [intent and outcome recording](../decisions/durable-facts.md) on the ordinary execution path.
- **Which implementations does the application supply?** A test could provide a faux model and an in-memory store. A local agent could use SQLite and a host that rediscovers pending work. Both would follow the same steps. Only the latter configuration could recover after process loss.
- **What additional work can the agent take on?** Scheduling starts a new dinner run each Sunday. Resuming an existing run after approval uses [ordinary run control](../decisions/suspension-and-resumption.md). Removing scheduling should leave this week's approval usable and next Sunday's trigger visibly blocked.

[D36](../decisions/built-in-durability.md) settles one part of the proposal. Even the smallest loop records its steps through a store. One path lets an offline test inspect the same facts the durable agent will need, at the cost of supplying a store for even a single answer. A standalone loop without a store would need another way to put commits before dispatch when durability is added. The [first proposed loop test](../questions.md#before-the-first-experiment) could exercise this boundary without a scheduler or a general capability registry.
