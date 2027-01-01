# D04 · One agent per thread, two lifetimes

**Clarified on 2026-12-30** · [Architecture](../architecture.md) · [Q06](../questions.md#before-choosing-an-execution-model)

Oil pairs one agent with one conversation thread in both setups.

- **Conversation-scoped agent.** Each new thread gets its own agent. The agent's work belongs to that conversation.
- **Long-lived agent.** The same agent and thread persist over time. The agent can have standing responsibilities and act between messages. Fridgedoor uses this setup.

Either setup can recover from a crash or wait for approval. A [run](execution-vocabulary.md) tracks work to an outcome within the conversation, even across retries and restarts. One thread can contain many runs over time. [D30](agent-concurrency.md) allows one active loop. Whether a suspended run keeps the conversation busy remains [open](../questions.md#run-control).

## What we explored

Design discussion on 2026-12-30. The [Sunday planning example](../project.md#the-household-assistant) needs the same agent to remember a standing instruction next week. The [cancellation example](../explorations/cancellation.md) also needs to distinguish this week's work from the standing instruction.

We considered a household agent with separate threads for different tasks. That would require deciding how to share history and route work among them. Fridgedoor uses one ongoing conversation, so we need to handle pending approvals and new requests together. Revisit the mapping if an application needs independent histories under one agent identity.

The [Blood queue example](../explorations/run-control.md#what-blood-already-offers) separates steering and follow-ups by agent. Oil still needs to identify which work a correction, approval or cancellation targets within that agent.
