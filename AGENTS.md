# Working on Oil

Jeremy is learning how durable agents work by building a framework in Blood. Fridgedoor is the first application. The pace and the reasons behind each decision matter.

## Start here

1. Find the assigned issue in the [implementation roadmap](docs/roadmap.md). Check its prerequisites, GitHub status and [first experiment](docs/questions.md#before-the-first-experiment) before starting. Read the [mission](README.md), [project notes](docs/project.md) and [decision log](docs/decisions.md).
2. Check the [architecture map](docs/architecture.md) and follow the decision links for the piece under discussion.
3. Check the working tree before editing. Run the [offline workspace checks](docs/explorations/blood-workspace.md#check-the-workspace-offline) with Blood 0.0.30. The [workspace](docs/explorations/blood-workspace.md), [model provider](docs/explorations/faux-model.md) and [inner loop](docs/explorations/inner-loop.md) experiments establish the native test path. The [tool dispatch](docs/explorations/tool-dispatch.md) and [permissions](docs/explorations/tool-permissions.md) experiments verified nested identities, validation, both policy checks and rechecking a held call. For [#7](https://github.com/jer-k/oil/issues/7), the [Blood Lua experiment](docs/explorations/blood-lua-dispatch.md#integrated-results) verified the shared dispatcher contract with the executor double, including held calls and failed appends. [D38](docs/decisions/default-sandbox.md) and [D39](docs/decisions/sandbox-dispatch.md) describe that implementation. The system Lua and Bubblewrap implementation was a [prototype](docs/explorations/local-code-mode.md). After review of #7, check how a synthetic [MCP server](https://github.com/jer-k/oil/issues/8) fits the same tool interface.
4. Build and test on Jeremy’s laptop. [D34](docs/decisions/local-host.md) sets a replaceable local Blood host with SQLite. Cloudflare is a likely later target. OpenAI is the first live provider. Local ChatGPT plan access has been researched and still needs a live test.

## Decision checkpoint

1. Before implementing a ticket, check the decisions and investigate what the pinned Blood toolchain already provides. Summarize the proposed approach, alternatives and unresolved decisions. Use disposable experiments to answer factual questions.
2. Discuss consequential choices with Jeremy before implementing them. These include new dependencies or host requirements, architectural boundaries, public behavior, policies and default limits. Explain the tradeoff with a concrete workload. A successful experiment establishes feasibility. Jeremy decides whether to adopt it.
3. When delegating, include the agreed scope and decisions in the brief. If a new consequential choice arises, the implementer should report it to the reviewer and pause the affected work. Proceed with routine details and choices Jeremy already approved.
4. Review the diff against the agreed design as well as the tests. Check for new requirements, fallback behavior and hardcoded limits. Send deviations back for correction. Review the PR with Jeremy before merging.

## Testing and review

For each component, name the behavior that must hold and the failure that would break it. Keep a readable example and consult the relevant section of `blood guide testing` on the pinned toolchain. Choose additional checks to suit the risk.

- Use property tests when a rule should hold across many inputs or sequences. Generate cases with seeded `std.Tape` tests or `verify.property`. For example, vary the faux model's script and calls independently, then check each response and the remaining entries.
- Consider model checking for small state machines. State the bounds and assumptions, then check that the implementation follows the model. Use `requires` and `ensures` for runtime contracts where useful.
- Use simulation to exercise timing, scheduling and failure points. Verify that the fault fired. Claims about surviving process loss need a real restart against persistent storage.
- For [Blood Lua](docs/decisions/default-sandbox.md), inherit `lua.Limits.standard()` and let applications and trials override VM limits through the executor layer. Keep test timeouts on the runner. Leave run budgets to [D15](docs/decisions/execution-limits.md) and [#12](https://github.com/jer-k/oil/issues/12). Exercise realistic payloads and sequences before proposing additional limits.
- During review, check that the tests reach the important cases and would catch a broken implementation. Run the [offline checks](docs/explorations/blood-workspace.md#check-the-workspace-offline) and any additional verification the change needs. Record how to reproduce generated failures, including a seed or replay token. Distinguish sampled results, bounded exploration and proofs in the handoff.

## Design notes by topic

- [D04](docs/decisions/agent-lifetimes.md) gives Fridgedoor one long-lived agent with one thread.
- [D14](docs/decisions/cancellation.md) settles cancellation principles. The [implementation questions](docs/questions.md#cancellation) are deferred. [D15](docs/decisions/execution-limits.md) settles execution limits. [D16](docs/decisions/retry-policies.md) covers global and per-tool retries. [D17](docs/decisions/suspension-and-resumption.md) settles durable waits and host responsibilities. The run control principles are recorded.
- [D18](docs/decisions/dependency-injection.md) settles independent dependency replacement. [D19](docs/decisions/faux-model.md) adds a first-party faux model.
- [D20](docs/decisions/eval-package.md) puts `oil.eval` and `oil.agent` in one workspace. [D21](docs/decisions/eval-harness.md) covers scenarios, assertions, fault injection and isolated trials. We reviewed Blood’s HTTP stub and chaos tests in source only. [Q102–Q103](docs/questions.md#proving-it-works) ask how to prove a fault fired even if a retry hides it. [One retry across a restart](docs/explorations/eval-dependencies.md#one-retry-across-a-restart) is a proposed test of what the harness needs from the durable runtime. Before choosing how to register tools, check whether the [real handler can use a synthetic service](docs/explorations/eval-dependencies.md).
- [D22](docs/decisions/execution-vocabulary.md) settles conversation, run, turn and step. The [OpenTelemetry mapping](docs/explorations/genai-tracing.md) is a source review. The [recovery comparison](docs/explorations/recovery-strategies.md) is a source review.
- [D23](docs/decisions/eval-exporter.md) puts recording in the storage exporter. The agent loop and model calls need no recording flag. [D24](docs/decisions/run-history.md) requires later export of retained runs even without an exporter at execution time. The calendar check is untested.
- [D25](docs/decisions/event-recovery.md) rebuilds conversation and run state from committed events. The [two histories check](docs/explorations/recovery-strategies.md#decision-and-a-check-for-later) is untested. [D26](docs/decisions/durable-facts.md) settles durable facts, intent and derived state. [Exporters as consumers](docs/explorations/storage.md#exporters-as-independent-consumers) is a source review only. Delivery guarantees remain open under [Q47](docs/questions.md#storage). Dependency snapshots are a separate follow-up.
- [D35](docs/decisions/upgrades.md) settles in-place upgrades and automatic resumption of compatible work. The [upgrade trials](docs/explorations/upgrades.md#a-check-for-later) remain untested. The [durable execution principles](docs/questions.md#durable-execution-decisions) are recorded.
- [D36](docs/decisions/built-in-durability.md) requires the same execution records with an in-memory or persistent store. The [offline loop tests](docs/explorations/inner-loop.md#observations) verified ordering in memory with native examples, 1,024 sampled program sequences, and exhaustive transitions within a bounded model. Crash recovery needs a separate test. [D37](docs/decisions/agent-composition.md) starts with native Blood services and layers. Defer a capability registry until features show a shared lifecycle need.
- [D33](docs/decisions/executor-recovery.md#parallel-calls-on-restart) includes an untested ordering example. Leave scheduling, conflicting writes and host API details for implementation.

## Deferred work

- Jeremy deferred [context and compaction](docs/explorations/context.md#research-to-pick-up-later) and [long-term memory](docs/decisions/storage.md#long-term-memory) until implementation. He also deferred [transactional outbox research](docs/explorations/transactional-outbox.md) and the [pending grocery approval scenario](docs/scenarios/pending-grocery-approval.md).
- The [events](docs/explorations/events.md) and [run control](docs/explorations/run-control.md) comparisons are source reviews. Reconnection and crash tests remain open.
- We ran 46 focused [Threads tests](docs/explorations/threads.md#reproducing-the-threads-tests) locally.
- The [tool effects exploration](docs/explorations/tool-effects.md) compares exact retries with receipt lookups. [D27](docs/decisions/tool-recovery.md) keeps recovery at the tool call boundary. [D28](docs/decisions/tool-definitions.md) makes the tool definition the sole source of recovery capabilities. [D29](docs/decisions/tool-call-identity.md) uses saved call identity for retries. Under D31 nested calls need distinct identities within the script.
- The [runtime comparison](docs/explorations/agent-concurrency.md) is a source review. [D30](docs/decisions/agent-concurrency.md) settles one actor per agent with host-enforced exclusive access.
- [D31](docs/decisions/code-mode.md) makes Code Mode the only path to tools. [D32](docs/decisions/code-mode-executor.md) makes the executor a replaceable Blood dependency. The [local experiment](docs/explorations/local-code-mode.md) verified Blood's Lua package and BloodJS on Blood 0.0.30 and exercised system Lua 5.4 through Oil's dispatcher. Cloudflare Dynamic Workers remain a candidate for a later host. [D33](docs/decisions/executor-recovery.md) sets shared recovery guarantees. Defer mechanisms until implementation.
- The [host comparison](docs/explorations/host-responsibilities.md) is a source review. No local restart test has run.
- Jeremy deferred [automations](docs/explorations/automations.md). The roadmap lists implementation dependencies. Follow its build order even when the GitHub numbers differ. Use scenarios to test the assigned component and keep its public interface independent of Fridgedoor.

## How to continue

- Work on one agreed question at a time. Record implementation questions in [the backlog](docs/questions.md) and revisit them when code or an experiment can distinguish the options. If Jeremy has chosen the experiment, carry it through and verify it.
- Record scenarios Jeremy wants to revisit in the [scenario index](docs/scenarios/README.md). Keep the dialogue, competing designs and open questions together.
- Keep examples and experimental findings distinct. Verify Blood syntax and package behavior against the selected toolchain. Earlier sketches of agent APIs were hypothetical.
- Use synthetic household data. Keep experiments local unless a task calls for an external integration. Reading the sibling Fridgedoor project for context doesn't require changing it.
- Capture an experiment's setup, expected behavior, observed behavior, limits and reproduction steps in its note. Link any resulting decision back to the question. Preserve unresolved alternatives.
- Include a “What we explored” section in each new decision or exploration. Link directly to relevant docs, code, tests or previous experiments. Explain what each source taught us, what Blood already offers and what Oil might build. Date the research, pin code links when possible and distinguish source review from results we reproduced.
- Use descriptive filenames without numeric prefixes for decisions and explorations.
- When Jeremy agrees on an architectural piece, give it a [decision file](docs/decisions.md#recording-the-next-decision) and link it from the [map](docs/architecture.md). Keep speculative pieces out of the map.
- Leave a short handoff with what changed, what was verified, and the next question. Update this starting point when the project moves on.
