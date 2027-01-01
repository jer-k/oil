# Scenarios to revisit

These examples give us concrete ways to compare designs. Each remains open until we record what we learned in an experiment or [decision](../decisions.md).

| Scenario | Question to revisit |
| --- | --- |
| [The second Sunday](../explorations/automations.md) | Can a program that sent a Tuesday reminder handle a Thursday conflict and a week with no conflicts? |
| [A chore question interrupts grocery approval](pending-grocery-approval.md) | In one thread, what keeps the dinner plan available while the agent answers a different question? |
| [One write, four places to fail](../decisions/eval-harness.md#one-write-four-places-to-fail) | Can we prove where a failure occurred even if a retry hides it? |
| [Milk added, soccer time still pending](../explorations/durable-execution.md) | How does Oil retry one tool without repeating a completed write in the same turn? |
| [The lost grocery receipt](../explorations/lost-receipt.md) | Can Oil tell whether the grocery service added milk before a crash? |
| [A calendar correction during compaction](../explorations/context.md#one-comparison-for-all-three) | Does the revised plan survive a restart without reviving an old approval? |
| [A phone disconnects during a reply](../explorations/events.md#a-small-comparison-to-try-later) | What can a returning client recover if it missed a notification? |
| [Two identical lists, two different receipts](../explorations/run-recordings.md#two-identical-lists-two-different-receipts) | What must we preserve to reproduce the behavior of an interrupted write? |
| [Astra adds eggs, Luna checks twice](../explorations/run-recordings.md) | Can we reuse a run for a fresh eval when the new model takes a different path? |
| [Milk is already on the list](../explorations/eval-dependencies.md) | Can we run the real grocery tools against one synthetic household and detect a redundant write? |

When a conversation exposes a design choice worth deferring, capture the exchange, the alternatives and an observation that would help us choose. Link the relevant [open question](../questions.md). If an exploration already describes the scenario, link to it here.
