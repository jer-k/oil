# Oil

*Blood is to humans as oil is to robots.*

## Mission

**Learn how durable agents work by building a framework from scratch in [Blood](https://github.com/anomalyco/blood).**

Oil pairs [one agent with one thread](docs/decisions/agent-lifetimes.md). A conversation can have its own agent, or a long-lived agent can keep one ongoing thread and act between messages. Either may need to resume interrupted work.

Fridgedoor's household assistant is our first application. Imagine it proposes a week of dinners on Sunday. A parent approves the plan on Tuesday, after a deployment. What must the agent remember to add the right groceries exactly once?

## Where to start

Use the [Blood workspace setup](docs/explorations/blood-workspace.md) to check the workspace offline and reproduce the native package experiment. Follow the [implementation roadmap](docs/roadmap.md) through the [in-memory store](https://github.com/jer-k/oil/issues/2), [model provider and faux model](https://github.com/jer-k/oil/issues/3) and [inner agent loop](https://github.com/jer-k/oil/issues/4). The [GitHub milestones](https://github.com/jer-k/oil/milestones) track progress.

## A recovery question

An agent adds milk to the grocery list and crashes before it can record that the write succeeded. How can it pick up where it left off without adding milk twice?

Now imagine it crashed just **before** the grocery service received the request. What evidence would let the agent tell those two stories apart?

## How we're working

We're taking one architectural principle at a time. We'll record implementation questions and revisit them when a small experiment can help us choose. A useful result might be discovering the limits of a guarantee we'd hoped to provide.

The first Blood workspace experiment runs locally. We’ll build and test the agent on a laptop with a [local Blood host and SQLite](docs/decisions/local-host.md). Cloudflare is a likely later deployment target.

- [Architecture](docs/architecture.md) maps the pieces of an agent as we decide on them, starting with the agent loop.
- [Project notes](docs/project.md) explain the household workflow, the boundary between Oil and Fridgedoor, and the ideas we've explored.
- [Scenarios to revisit](docs/scenarios/README.md) collect conversations and failure cases for comparing designs later.
- [Open questions](docs/questions.md) group the decisions by when we need them.
- [Decision log](docs/decisions.md) records the direction we've agreed on and why.
- [The lost receipt](docs/explorations/lost-receipt.md) illustrates the tool recovery rules in [issue #10](https://github.com/jer-k/oil/issues/10).
- [Composing an agent](docs/explorations/composable-agents.md) looks at Cloudflare Agents and how its capabilities could fit Blood.
- [Storage](docs/decisions/storage.md) covers multiple destinations and links to the [restart example](docs/explorations/storage.md).
- [Context and compaction](docs/questions.md#context-and-compaction) lists the open questions and links to the [comparison plan](docs/explorations/context.md#research-to-pick-up-later).
- [Handoff](AGENTS.md) explains how to continue the project with Jeremy.
