# Project notes

## Agent lifetimes

[Decision D04](decisions/agent-lifetimes.md) pairs each agent with one thread. A conversation-scoped agent belongs to its thread for the life of that conversation. A long-lived agent keeps one ongoing thread and can act between messages.

Six capabilities let us test that distinction against Fridgedoor. These are design goals. The examples leave open which capabilities an application enables by default.

| Capability | A behavior we want to be able to demonstrate |
| --- | --- |
| Persistent identity | The same household assistant owns next Sunday's plan after a deployment. |
| Persistent memory | A dietary preference given last month is available for this week’s plan when the requester may use it. |
| Durable execution | A crash during a grocery write leaves enough evidence to recover or flag an uncertain outcome. |
| Suspension | A proposal can wait days for approval without keeping a process alive. |
| Autonomy | Sunday afternoon starts the planning work even if nobody sends a message. |
| Concurrency | A question about chores arrives in the same thread while a dinner plan awaits approval. How should the agent handle both? |

## The household assistant

Fridgedoor is an existing TypeScript application for calendars, chores, meals, shared lists and other household activities. Fridgedoor has one long-lived household agent with one ongoing thread. Some information belongs to the household and some should stay private.

A standing instruction gives us a way to test the whole idea.

> Every Sunday afternoon, plan dinners for the coming week, taking into account our calendar and dietary preferences. Ask me to approve the plan before adding groceries.

1. Remember who asked, the schedule and the household time zone.
2. On Sunday, read the calendar, meal plans and preferences available to that person. Propose dinners.
3. Wait for the right person to review the proposal. New messages may arrive in the same thread in the meantime.
4. Before writing, check what the person approved, whether they still have permission, and whether the plan or shopping list has changed.
5. Add the approved items, retain the receipt, and report what happened. Keep the standing instruction for next Sunday.

This is a design scenario. The existing weekly grocery operation reviews **saved** dinners. We still need to decide when proposed dinners become saved dinners and whether grocery approval is a separate interaction. An old approval shouldn't silently authorize a changed basket.

## What already exists

Fridgedoor's TypeScript MCP server exposes household tools over Streamable HTTP. It calls a typed Effect HTTP API that owns validation, persistence and concurrency. The project has explored Pi Durable and Yielded against local tools. Those experiments belong to Fridgedoor. Oil has no runtime or dependency on either project.

The local Fridgedoor checkout at revision `8574bbf6` provides useful reference material. These paths are relative to that repository.

| Source | What to look for |
| --- | --- |
| `docs/mcp.md` | Transport, tool contracts and access limitations. The documented MCP endpoint doesn't authenticate individual members. |
| `apps/mcp/skills/plan-dinners/SKILL.md` | Which facts to show a parent, which arguments to preserve, and when to ask again. |
| `docs/meal-groceries.md` | Review versions, ordered selections, receipt lookup by retry and conflict handling. |
| `apps/server/test/dinners/week-groceries.test.ts` | An exact retry returns the original receipt even after the list is removed. Reordering the selection under the same ID conflicts. |

Use synthetic households for exploration. A trusted member identity and permission checks at the application are still design work. A model's decision to obey a household rule cannot enforce it.

## What might belong in Oil

[D22](decisions/execution-vocabulary.md) defines the execution hierarchy.

- An agent’s **conversation** is its single thread. It can span many **runs**, including scheduled work that begins while nobody has the app open.
- Each **turn** groups one model response and the tools it requests. A **step** is a logical operation within a turn, such as a model call or tool execution.
- **Memory** contains facts and preferences the agent may use later. **Execution state** tells the runtime what it still owes someone. Remembering that a parent likes pasta doesn't tell us whether they approved this week's shopping list.

A possible division of responsibilities gives Oil control over when work runs and how it resumes. Fridgedoor defines what a meal plan means, which operations are permitted, and how to recognize a completed write. The MCP integration connects the two. We'll revisit that split as we learn.

## Ideas we want to test

**Durability.** [One run with two tool calls](explorations/durable-execution.md) explores which work to resume. [D25](decisions/event-recovery.md) uses committed events to reconstruct the conversation and outstanding work. A [lost receipt](explorations/lost-receipt.md) illustrates what that history alone cannot tell us.

**Dependency injection.** Blood's [services and layers](https://github.com/anomalyco/blood/blob/dev/docs/guide/effects.md) let us provide implementations and wrap them to observe calls. A wrapper can record a request, but it can't make two independent stores commit atomically. The [MCP client](https://github.com/anomalyco/blood/tree/dev/pkg/mcp/client) and [in-memory client/server pair](https://github.com/anomalyco/blood/blob/dev/pkg/mcp/testing/testing.blood) are candidates for exercising protocol behavior in tests.

**Testing and evals.** The [grocery list example](explorations/eval-dependencies.md) explores which dependencies to replace. Use a scripted model to force a failure through real handlers and inspect the resulting state. Use a live model on the same initial state to measure how often it chooses a good action. For example, force an unauthorized chore deletion to test enforcement, then separately measure how the model responds to the child's request.

**Replay.** The primary store handles recovery. The [eval exporter](decisions/eval-exporter.md) uses the same committed records to create a [portable recording](explorations/run-recordings.md) for offline reproduction and new evals. To compare models end to end, start each with the same task and initial world. Giving a smaller model another model's earlier decisions measures its ability to continue from that point. A recording that only answers the original tool calls can also penalize valid alternate paths. Reserve that setup for questions it can answer. [Anthropic's discussion of replay bias](https://alignment.anthropic.com/training/evaluations/) explains these limitations.

## Research leads

- [Threads recovery and eval tests](explorations/threads.md) use a shared runner. The local review covers six interrupted histories and a proposed Blood exercise.

- Compare [Temporal](https://docs.temporal.io/workflow-execution), [Cloudflare Workflows](https://developers.cloudflare.com/workflows/), Pi Durable and Yielded on the same [lost receipt](explorations/lost-receipt.md). Find out what each persists before a call and who handles uncertain outcomes.
- Compare the [Blood implementations we reviewed](decisions/agent-loop.md#blood-implementations-worth-reading) on a single tool call. Can we inspect the next model input and tell which component owns the conversation?
- After [local development and testing](decisions/local-host.md), explore whether the native Blood process can be adapted to run as a WebAssembly module in a [Cloudflare Durable Object](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/). [workers-blood](https://github.com/morinokami/workers-blood/tree/main/examples/durable-objects) and [nanocode-blood](https://github.com/nanocodexyz/nanocode-blood) illustrate two approaches. Verify the toolchain and runtime limits before choosing a deployment approach.
