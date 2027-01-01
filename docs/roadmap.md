# Building Oil

The [architecture](architecture.md) shows how Oil fits together. This roadmap gives the recommended build order. Follow the tables from top to bottom and use **Builds on** to find the components each issue needs. Issue numbers stay stable when work moves between milestones.

## How to pick up a component

1. Check the [GitHub milestones](https://github.com/jer-k/oil/milestones) for current status and any work already underway. Read the [handoff](../AGENTS.md) and the decisions linked from the issue.
2. Build the smallest public boundary the next component can use. Keep the real agent loop and swap external dependencies through Blood layers. Use the [open questions](questions.md) to identify choices that still need evidence.
3. Add tests for the component. Use the [household examples](project.md#the-household-assistant) for fixtures and verification. Record the result, how to reproduce it and any unresolved tradeoffs. Discuss changes to settled behavior with Jeremy.

## How the inner loop fits together

The [workspace](explorations/blood-workspace.md) separates the runtime from the eval harness. The [in-memory store](https://github.com/jer-k/oil/issues/2) records a model attempt. The [provider interface and faux model](https://github.com/jer-k/oil/issues/3) perform a single inference using that store. The [inner loop](https://github.com/jer-k/oil/issues/4) owns the conversation, decides when to request another inference and hands programs to a replaceable executor.

The first milestone uses an executor double. The next milestone implements actual nested calls, permissions, the sandbox and MCP. This lets the loop tests run without credentials, a database or a script engine. Later integrations can reuse the same tests.

## Build order

### [01 · Inner agent loop](https://github.com/jer-k/oil/milestone/1)

Build the offline core of oil.agent in dependency order. Start with the Blood workspace, in-memory execution records and model provider. Integrate them in a loop with an injected Code Mode executor double.

[Design](decisions/agent-loop.md) · [Related questions](questions.md#building-the-first-model-and-tool-loop)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#1](https://github.com/jer-k/oil/issues/1) | Set up a reproducible local Blood workspace | Start here |
| [#2](https://github.com/jer-k/oil/issues/2) | Implement the in-memory primary store for a model step | [#1](https://github.com/jer-k/oil/issues/1) |
| [#3](https://github.com/jer-k/oil/issues/3) | Define the model provider interface and implement the faux model | [#2](https://github.com/jer-k/oil/issues/2) |
| [#4](https://github.com/jer-k/oil/issues/4) | Build the inner agent loop | [#2](https://github.com/jer-k/oil/issues/2), [#3](https://github.com/jer-k/oil/issues/3) |

### [02 · Code Mode, tools and permissions](https://github.com/jer-k/oil/milestone/2)

Implement the path from a program to an authorized tool invocation. Keep the executor, native tools and MCP adapter independently replaceable.

[Design](decisions/code-mode.md) · [Related questions](questions.md#tool-permissions)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#5](https://github.com/jer-k/oil/issues/5) | Implement tool registration and nested call dispatch | [#4](https://github.com/jer-k/oil/issues/4) |
| [#6](https://github.com/jer-k/oil/issues/6) | Enforce application authorization and agent permissions | [#5](https://github.com/jer-k/oil/issues/5) |
| [#7](https://github.com/jer-k/oil/issues/7) | Implement the first local Code Mode executor | [#4](https://github.com/jer-k/oil/issues/4), [#5](https://github.com/jer-k/oil/issues/5), [#6](https://github.com/jer-k/oil/issues/6) |
| [#8](https://github.com/jer-k/oil/issues/8) | Adapt MCP servers to the Oil tool interface | [#5](https://github.com/jer-k/oil/issues/5), [#6](https://github.com/jer-k/oil/issues/6), [#7](https://github.com/jer-k/oil/issues/7) |

### [03 · Storage, local host and events](https://github.com/jer-k/oil/milestone/3)

Rebuild runs from SQLite and classify interrupted tool calls. Give each agent one active owner on the local host and expose committed progress through Events and Watch.

[Design](decisions/event-recovery.md) · [Related questions](questions.md#storage)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#9](https://github.com/jer-k/oil/issues/9) | Implement SQLite storage and event-based recovery | [#4](https://github.com/jer-k/oil/issues/4), [#5](https://github.com/jer-k/oil/issues/5) |
| [#10](https://github.com/jer-k/oil/issues/10) | Implement tool outcome reconciliation and retry eligibility | [#5](https://github.com/jer-k/oil/issues/5), [#8](https://github.com/jer-k/oil/issues/8), [#9](https://github.com/jer-k/oil/issues/9) |
| [#11](https://github.com/jer-k/oil/issues/11) | Build the local host and single-agent execution lifecycle | [#4](https://github.com/jer-k/oil/issues/4), [#9](https://github.com/jer-k/oil/issues/9), [#10](https://github.com/jer-k/oil/issues/10) |
| [#20](https://github.com/jer-k/oil/issues/20) | Implement event subscriptions and the Watch API | [#9](https://github.com/jer-k/oil/issues/9), [#11](https://github.com/jer-k/oil/issues/11) |

### [04 · Run control and resumption](https://github.com/jer-k/oil/milestone/4)

Implement the controls that govern an active or suspended run. Reuse them during Code Mode recovery and in-place upgrades.

[Design](decisions/suspension-and-resumption.md) · [Related questions](questions.md#run-control)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#12](https://github.com/jer-k/oil/issues/12) | Implement per-run execution limits and usage accounting | [#4](https://github.com/jer-k/oil/issues/4), [#5](https://github.com/jer-k/oil/issues/5), [#9](https://github.com/jer-k/oil/issues/9) |
| [#13](https://github.com/jer-k/oil/issues/13) | Implement retry policies and attempt tracking | [#10](https://github.com/jer-k/oil/issues/10), [#12](https://github.com/jer-k/oil/issues/12) |
| [#14](https://github.com/jer-k/oil/issues/14) | Implement durable waits, signals and host wakeups | [#11](https://github.com/jer-k/oil/issues/11), [#13](https://github.com/jer-k/oil/issues/13) |
| [#15](https://github.com/jer-k/oil/issues/15) | Implement steering and queued follow-ups | [#4](https://github.com/jer-k/oil/issues/4), [#11](https://github.com/jer-k/oil/issues/11), [#14](https://github.com/jer-k/oil/issues/14) |
| [#16](https://github.com/jer-k/oil/issues/16) | Implement cooperative, durable cancellation | [#12](https://github.com/jer-k/oil/issues/12), [#13](https://github.com/jer-k/oil/issues/13), [#14](https://github.com/jer-k/oil/issues/14), [#15](https://github.com/jer-k/oil/issues/15) |
| [#17](https://github.com/jer-k/oil/issues/17) | Implement durable approval gates for tool calls | [#6](https://github.com/jer-k/oil/issues/6), [#14](https://github.com/jer-k/oil/issues/14), [#15](https://github.com/jer-k/oil/issues/15), [#16](https://github.com/jer-k/oil/issues/16) |
| [#18](https://github.com/jer-k/oil/issues/18) | Implement Code Mode executor recovery | [#7](https://github.com/jer-k/oil/issues/7), [#10](https://github.com/jer-k/oil/issues/10), [#14](https://github.com/jer-k/oil/issues/14), [#17](https://github.com/jer-k/oil/issues/17) |
| [#19](https://github.com/jer-k/oil/issues/19) | Support in-place upgrades and blocked work recovery | [#9](https://github.com/jer-k/oil/issues/9), [#11](https://github.com/jer-k/oil/issues/11), [#17](https://github.com/jer-k/oil/issues/17), [#18](https://github.com/jer-k/oil/issues/18) |

### [05 · Eval harness and exporters](https://github.com/jer-k/oil/milestone/5)

Build oil.eval on public runtime interfaces. Add isolated trials, targeted fault injection, independent storage exporters and portable recordings.

[Design](decisions/eval-harness.md) · [Related questions](questions.md#proving-it-works)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#21](https://github.com/jer-k/oil/issues/21) | Build the Blood eval harness and isolated trial runner | [#3](https://github.com/jer-k/oil/issues/3), [#4](https://github.com/jer-k/oil/issues/4), [#6](https://github.com/jer-k/oil/issues/6), [#9](https://github.com/jer-k/oil/issues/9) |
| [#22](https://github.com/jer-k/oil/issues/22) | Implement targeted fault injection for eval trials | [#8](https://github.com/jer-k/oil/issues/8), [#14](https://github.com/jer-k/oil/issues/14), [#18](https://github.com/jer-k/oil/issues/18), [#21](https://github.com/jer-k/oil/issues/21) |
| [#24](https://github.com/jer-k/oil/issues/24) | Implement independent storage exporters | [#9](https://github.com/jer-k/oil/issues/9), [#20](https://github.com/jer-k/oil/issues/20) |
| [#25](https://github.com/jer-k/oil/issues/25) | Implement portable eval recordings and replay | [#21](https://github.com/jer-k/oil/issues/21), [#24](https://github.com/jer-k/oil/issues/24) |

### [06 · OpenAI integration and tracing](https://github.com/jer-k/oil/milestone/6)

Add the first live model provider, local plan authentication and optional OpenTelemetry tracing. Keep the offline test suite independent of live credentials.

[Design](decisions/model-provider.md) · [Related questions](questions.md#building-the-first-model-and-tool-loop)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#27](https://github.com/jer-k/oil/issues/27) | Implement the OpenAI model provider | [#3](https://github.com/jer-k/oil/issues/3), [#4](https://github.com/jer-k/oil/issues/4), [#7](https://github.com/jer-k/oil/issues/7) |
| [#28](https://github.com/jer-k/oil/issues/28) | Add local ChatGPT plan authentication to the OpenAI provider | [#8](https://github.com/jer-k/oil/issues/8), [#27](https://github.com/jer-k/oil/issues/27) |
| [#30](https://github.com/jer-k/oil/issues/30) | Add OpenTelemetry tracing for agent execution | [#20](https://github.com/jer-k/oil/issues/20), [#22](https://github.com/jer-k/oil/issues/22), [#27](https://github.com/jer-k/oil/issues/27) |

### [07 · Context and memory](https://github.com/jer-k/oil/milestone/7)

Build request assembly, compaction and optional long-term memory against the running agent. Use evals to choose the policies left open in the design notes.

[Design](decisions/run-history.md) · [Related questions](questions.md#context-and-compaction)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#31](https://github.com/jer-k/oil/issues/31) | Implement model context assembly and request budgeting | [#4](https://github.com/jer-k/oil/issues/4), [#6](https://github.com/jer-k/oil/issues/6), [#21](https://github.com/jer-k/oil/issues/21) |
| [#33](https://github.com/jer-k/oil/issues/33) | Implement recoverable conversation compaction | [#9](https://github.com/jer-k/oil/issues/9), [#25](https://github.com/jer-k/oil/issues/25), [#31](https://github.com/jer-k/oil/issues/31) |
| [#34](https://github.com/jer-k/oil/issues/34) | Add optional long-term memory to context assembly | [#31](https://github.com/jer-k/oil/issues/31), [#33](https://github.com/jer-k/oil/issues/33) |

### [08 · Scheduling and Fridgedoor](https://github.com/jer-k/oil/milestone/8)

Add recurring work to the long-lived agent. Assemble the local reference application through public Oil APIs and keep household policy in Fridgedoor.

[Design](decisions/agent-lifetimes.md) · [Related questions](questions.md#living-with-a-household-over-time)

| Issue | Component | Builds on |
| --- | --- | --- |
| [#36](https://github.com/jer-k/oil/issues/36) | Implement recurring schedules for long-lived agents | [#11](https://github.com/jer-k/oil/issues/11), [#14](https://github.com/jer-k/oil/issues/14), [#16](https://github.com/jer-k/oil/issues/16), [#19](https://github.com/jer-k/oil/issues/19) |
| [#37](https://github.com/jer-k/oil/issues/37) | Assemble the local Fridgedoor reference agent | [#8](https://github.com/jer-k/oil/issues/8), [#17](https://github.com/jer-k/oil/issues/17), [#21](https://github.com/jer-k/oil/issues/21), [#31](https://github.com/jer-k/oil/issues/31), [#36](https://github.com/jer-k/oil/issues/36) |

### [09 · Deferred design work](https://github.com/jer-k/oil/milestone/9)

Document open choices for reusable programs, data lifecycle and a possible Cloudflare host. Each ticket asks for a design decision before any feature or deployment commitment.

[Design](decisions/local-host.md) · [Related questions](questions.md#deployment-and-maintenance)

| Issue | Design task | Builds on |
| --- | --- | --- |
| [#38](https://github.com/jer-k/oil/issues/38) | Design a lifecycle for reusable Code Mode automations | [#18](https://github.com/jer-k/oil/issues/18), [#25](https://github.com/jer-k/oil/issues/25), [#36](https://github.com/jer-k/oil/issues/36) |
| [#39](https://github.com/jer-k/oil/issues/39) | Define retention, inspection and restore semantics | [#9](https://github.com/jer-k/oil/issues/9), [#10](https://github.com/jer-k/oil/issues/10), [#19](https://github.com/jer-k/oil/issues/19), [#25](https://github.com/jer-k/oil/issues/25) |
| [#40](https://github.com/jer-k/oil/issues/40) | Assess a Cloudflare Durable Object host for Oil | [#11](https://github.com/jer-k/oil/issues/11), [#14](https://github.com/jer-k/oil/issues/14), [#18](https://github.com/jer-k/oil/issues/18) |

## Where the earlier scenarios went

Each case now lives with the component responsible for the behavior. The earlier tickets remain available for their discussion history.

- [#23](https://github.com/jer-k/oil/issues/23) → [#14](https://github.com/jer-k/oil/issues/14) and [#22](https://github.com/jer-k/oil/issues/22). The restart test belongs with the wakeup implementation and the eval fault driver.
- [#26](https://github.com/jer-k/oil/issues/26) → [#21](https://github.com/jer-k/oil/issues/21) and [#25](https://github.com/jer-k/oil/issues/25). Independent trials belong to the eval runner. Recorded replay and continuation belong to the file loader.
- [#29](https://github.com/jer-k/oil/issues/29) → [#28](https://github.com/jer-k/oil/issues/28). The live tool round trip is part of provider authentication verification.
- [#32](https://github.com/jer-k/oil/issues/32) → [#31](https://github.com/jer-k/oil/issues/31). Window budgeting is part of assembling a model request.
- [#35](https://github.com/jer-k/oil/issues/35) → [#15](https://github.com/jer-k/oil/issues/15) and [#17](https://github.com/jer-k/oil/issues/17). Interleaved messages and approval routing are covered by run control and approval gates.
