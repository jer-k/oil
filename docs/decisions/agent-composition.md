# D37 · Start with Blood’s native dependency injection

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q37–Q38](../questions.md#composing-an-agent)

Compose agents with Blood services and layers. Functions declare the services they need. The application or test supplies implementations. Start without a capability registry or a common plugin interface.

For the [proposed offline test](../questions.md#before-the-first-experiment), supply a faux model, an in-memory primary store and a Code Mode executor double. The loop still [records every run](built-in-durability.md). Changing the model should leave the store and executor alone, as [D18](dependency-injection.md) requires.

A common lifecycle could give optional features one way to register for startup, route wakeups and resume pending work. Starting with ordinary wiring means we may repeat some coordination code. Revisit a shared interface when independent features need the same coordination and we can show the duplication in Blood.

## What we explored

Source review on 2027-01-01. No Oil code has run.

- [Blood’s effects guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L9-L36) shows how applications and tests supply layers with `provide`. The first experiment can exercise this directly.
- [Cloudflare’s capabilities](https://developers.cloudflare.com/agents/runtime/capabilities/#how-capabilities-run) share startup and alarm handling. Our [weekly dinner example](../explorations/composable-agents.md#a-test-for-the-boundary) gives us a future test of whether Oil needs similar coordination.
