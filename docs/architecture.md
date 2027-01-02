# Oil architecture

[Oil’s two first-party packages](decisions/eval-package.md) share a workspace. `oil.eval` uses the public interfaces of `oil.agent`. The runtime can run independently.

- [Eval harness](decisions/eval-harness.md) — scenarios, assertions, fault injection and isolated trials
- [Host](decisions/local-host.md) — replaceable, starting with a local Blood process and SQLite
- [Agent](decisions/agent-lifetimes.md) — one thread, conversation-scoped or long-lived
  - [Composition](decisions/agent-composition.md) — applications and tests supply native Blood services and layers
  - [Actor model](decisions/agent-concurrency.md) — the host provides one instance at a time and Oil serializes the loop
  - [Conversation](decisions/execution-vocabulary.md) — the agent’s single thread
    - Run — work tracked to an outcome
      - Turn — one model response and its requested tools
        - Step — a logical operation such as inference or tool execution
  - [Long-term memory](decisions/storage.md#long-term-memory) (optional capability)
  - [Watch](decisions/events.md#three-responsibilities) — current state and live updates
  - …
    - [Agent loop](decisions/agent-loop.md)
      - [Built-in durability](decisions/built-in-durability.md) — every run records its steps, even with an in-memory store
      - [Dependency injection](decisions/dependency-injection.md) — callers can replace each external dependency independently
      - [Model provider](decisions/model-provider.md) — OpenAI first
        - [Faux model](decisions/faux-model.md) — built-in scripted provider for offline tests
      - [Events](decisions/events.md) — subscribers observe the loop
        - [Event durability](decisions/event-durability.md) — committed transitions and ephemeral progress
        - [Durable facts](decisions/durable-facts.md) — persist intent and outcomes, derive state
      - [Storage](decisions/storage.md) — one replaceable primary store and an array of exporters
        - [Recovery](decisions/event-recovery.md) — rebuild the conversation and pending work from committed events
          - [Upgrades](decisions/upgrades.md) — version durable formats and resume compatible work automatically
        - [Run history](decisions/run-history.md) — export a retained run after it finishes
        - [Eval exporter](decisions/eval-exporter.md) — portable run files for the eval harness
      - [Code Mode](decisions/code-mode.md) — the only path to tools
        - [Executor](decisions/code-mode-executor.md) — supplied through Blood dependency injection
          - [Default sandbox](decisions/default-sandbox.md) — Blood’s Lua interpreter
          - [Sandbox dispatch](decisions/sandbox-dispatch.md) — one Oil dispatcher and a borrowed handle per program
          - [Executor recovery](decisions/executor-recovery.md) — shared guarantees, executor-specific resumption
        - [Tools](decisions/tools.md) — supplied by outer layers
          - [Tool recovery](decisions/tool-recovery.md) — one call is one step
            - [Tool definition](decisions/tool-definitions.md) — sole source of recovery capabilities
            - [Tool call identity](decisions/tool-call-identity.md) — retries keep the same step and call ID
      - Run control
        - [Steering and follow-ups](decisions/message-handling.md) — the application chooses
        - [Cancellation](decisions/cancellation.md) — cooperative and durable
        - [Execution limits](decisions/execution-limits.md) — the application sets per-run budgets and the loop enforces them
        - [Retry policies](decisions/retry-policies.md) — global and per tool, with explicit tool opt-in
        - [Suspension and resumption](decisions/suspension-and-resumption.md) — Oil saves the wait and the host wakes it
      - [Permissions](decisions/permissions.md)
        - Application authorization
        - Agent permissions

Read from the bottom up. The ellipsis marks what we haven't decided yet. As we agree on each piece, add it where it belongs and link to the decision that explains why.
