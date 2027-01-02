# Decision log

These entries capture the direction Jeremy has set since the initial discussion on 2026-12-30. The [open questions](questions.md) track choices we haven't made.

## D01 · Learn by building one piece at a time

**Agreed.** Our [mission](../README.md#mission) is to learn how durable agents work by building a framework from scratch in Blood. We measure progress by what we can explain and demonstrate about an agent's behavior when work is interrupted. Speed to release and adoption by other developers are secondary.

We'll design and implement small pieces together. Discuss consequential choices before coding, then record what we tried, what surprised us, and what we would change.

We can study existing runtimes and reuse libraries. Which pieces are worth implementing ourselves depends on what the experiment is meant to teach us.

## D02 · Build Oil in Blood, with Fridgedoor as its first application

**Agreed.** Oil is the framework. Fridgedoor gives it real tasks, long pauses, several people with different permissions, and writes that can go wrong. Household concepts belong in that application. Before adding a general abstraction to Oil, identify the problem it solves there.

Blood's services and layers give us a way to vary dependencies in tests and live runs. We'll investigate where that helps with recovery. Later decisions cover [event recovery](decisions/event-recovery.md) and the [first local host with SQLite](decisions/local-host.md).

## D03 · Keep the initial exploration Blood-native

**Agreed.** Focus on an agent, MCP tools and evaluations written in Blood. The earlier ideas for a cross-language CLI, YAML cases and a TypeScript SDK can wait. They would put most of the interesting interactions outside the language we're trying to learn.

Standard MCP gives us a way to work with the existing Fridgedoor server. Building a Blood server for a small set of tools is also on the table. We haven't committed to porting the full catalog.

## D04 · Support both single conversations and long-lived agents

[One agent per thread, two lifetimes](decisions/agent-lifetimes.md) · [Architecture](architecture.md)

All [six capabilities](project.md#agent-lifetimes) are in scope for Oil. We still need to decide how applications compose them and what state belongs to each lifetime. See [Q06](questions.md#before-choosing-an-execution-model).

## D05 · Work from the bottom up

**Agreed on 2026-12-30.** We'll pick one concrete behavior, build the smallest Blood experiment that exercises it, and record what we can demonstrate. The result should tell us which piece to explore next.

The [composition research](explorations/composable-agents.md) gives us useful hypotheses. Designing the full set of interfaces now would commit us to boundaries we haven't tested. We'll accept some rework as we discover what different behaviors share. The [lost receipt](explorations/lost-receipt.md) is one candidate for the first experiment.

## D06 · The agent loop is Oil’s base primitive

[Decision and rationale](decisions/agent-loop.md) · [Architecture](architecture.md)

## D07 · Start with OpenAI and keep the model provider replaceable

[Decision and local subscription research](decisions/model-provider.md) · [Architecture](architecture.md)

## D08 · Use one replaceable primary store and an array of exporters

[Storage and long-term memory](decisions/storage.md) · [Architecture](architecture.md)

## D09 · Outer layers supply tools to the agent loop

[Tool sources and responsibilities](decisions/tools.md) · [Architecture](architecture.md)

## D10 · Separate application authorization from agent permissions

[Agent permissions and application authorization](decisions/permissions.md) · [Architecture](architecture.md)

## D11 · Separate Events, Storage and Watch

[Observational subscribers and recovery](decisions/events.md) · [Architecture](architecture.md)

## D12 · Emit durable events only after commit

[Durable transitions and ephemeral progress](decisions/event-durability.md) · [Architecture](architecture.md)

## D13 · Expose steering and follow-ups to the application

[Message handling](decisions/message-handling.md) · [Architecture](architecture.md)

## D14 · Make cancellation cooperative and durable

[Cancellation principles and deferred questions](decisions/cancellation.md) · [Architecture](architecture.md)

## D15 · Enforce configurable limits on each run

[Execution limits and recovery](decisions/execution-limits.md) · [Architecture](architecture.md)

## D16 · Support global and per-tool retry policies

[Retry safety, limits and recovery](decisions/retry-policies.md) · [Architecture](architecture.md)

## D17 · Make suspension and resumption part of run control

[Durable waits and host responsibilities](decisions/suspension-and-resumption.md) · [Architecture](architecture.md)

## D18 · Let applications replace each external dependency independently

[Dependency injection through ordinary application wiring](decisions/dependency-injection.md) · [Architecture](architecture.md)

## D19 · Ship a faux model with Oil

[First-party scripted model for offline tests](decisions/faux-model.md) · [Architecture](architecture.md)

## D20 · Build oil.eval on the public interfaces of oil.agent

[Two first-party packages in one workspace](decisions/eval-package.md) · [Architecture](architecture.md)

## D21 · Exercise the agent under controlled failures

[Scenarios, assertions, fault injection and isolated trials](decisions/eval-harness.md) · [Architecture](architecture.md)

## D22 · Conversation, run, turn and step

[Execution vocabulary and a worked example](decisions/execution-vocabulary.md) · [Architecture](architecture.md)

## D23 · Configure eval recording through the exporter

[Portable eval recordings](decisions/eval-exporter.md) · [Architecture](architecture.md)

## D24 · Retain enough run history to export an eval later

[Run history and on-demand exports](decisions/run-history.md) · [Architecture](architecture.md)

## D25 · Rebuild conversation and run state from committed events

[Recovery from the primary store’s event history](decisions/event-recovery.md) · [Architecture](architecture.md)

## D26 · Persist intent and outcomes, derive state

[Choosing durable facts](decisions/durable-facts.md) · [Architecture](architecture.md)

## D27 · Recover at the tool call boundary

[Tool recovery and external effects](decisions/tool-recovery.md) · [Architecture](architecture.md)

## D28 · The tool definition is authoritative for recovery

[Tool definitions and retry policy](decisions/tool-definitions.md) · [Architecture](architecture.md)

## D29 · Retry the saved tool call

[Tool call identity and MCP retries](decisions/tool-call-identity.md) · [Architecture](architecture.md)

## D30 · One active loop per agent

[Actor model and host responsibilities](decisions/agent-concurrency.md) · [Architecture](architecture.md)

## D31 · All tool calls go through Code Mode

[Code Mode and nested tool calls](decisions/code-mode.md) · [Architecture](architecture.md)

## D32 · Make the Code Mode executor replaceable

[Executor responsibilities and candidates](decisions/code-mode-executor.md) · [Architecture](architecture.md)

## D33 · Oil defines recovery guarantees and each executor chooses how to resume

[Executor recovery](decisions/executor-recovery.md) · [Architecture](architecture.md)

## D34 · Build and test locally with a replaceable host

[Local Blood host and SQLite](decisions/local-host.md) · [Architecture](architecture.md)

## D35 · Upgrade in place and resume compatible work automatically

[Upgrades and versioning](decisions/upgrades.md) · [Architecture](architecture.md)

## D36 · Build durability into every agent loop

[Built-in durability and in-memory storage](decisions/built-in-durability.md) · [Architecture](architecture.md)

## D37 · Start with Blood’s native dependency injection

[Agent composition](decisions/agent-composition.md) · [Architecture](architecture.md)

## D38 · Use Blood Lua as the default Code Mode sandbox

[Default sandbox](decisions/default-sandbox.md) · [Architecture](architecture.md)

## D39 · Share one Oil dispatcher across sandbox adapters

[Sandbox dispatch](decisions/sandbox-dispatch.md) · [Architecture](architecture.md)

## Recording the next decision

For each new architectural decision, write a separate file in `docs/decisions/` and link it from the [architecture map](architecture.md) and this log. Give the entry a date and a stable ID. Link the question. Include a “What we explored” section with dated, direct references and what each teaches us about building or reusing the piece in Blood. See the [agent loop example](decisions/agent-loop.md#what-we-explored). State the choice, the strongest alternative, why we chose it, what it costs us, and what would make us revisit it. If a choice changes, link the old entry to the new one so the reasoning survives.
