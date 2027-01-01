# D20 · Build oil.eval on the public interfaces of oil.agent

**Agreed on 2026-12-31** · [Architecture](../architecture.md) · [Q101](../questions.md#proving-it-works)

Maintain two first-party Blood packages in one Oil workspace. `oil.agent` owns the runtime and its public interfaces. `oil.eval` supplies evaluation tools and depends on `oil.agent`. Applications can use the runtime without the eval package.

For the [grocery scenario](../explorations/eval-dependencies.md#one-scenario-two-trials), Fridgedoor supplies a fresh household and checks the list. The harness can supply [Oil’s faux model](faux-model.md) through the same interface as a live provider. If the harness needs private runtime state, first check what an application would need to observe or [inject](dependency-injection.md) to run that test itself.

## What we explored

Source review on 2026-12-31, before Oil had Blood packages.

- Blood’s [package guide](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/packages.md#L3-L24) shows how a workspace groups packages and how an application can declare a test dependency. An eval program can use a regular dependency instead.
- Blood’s [MCP testing package](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/package.blood#L3-L8) depends on the core and client. Its [in-memory pair](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/testing.blood#L1-L19) exercises them through public types. That gives Oil a precedent for keeping test utilities optional.

The [workspace experiment](../explorations/blood-workspace.md) on 2027-01-01 verified the dependency direction with a native test in a disposable workspace. A consumer then built in the same workspace after `oil.eval` was removed.

A single package would simplify setup. Separate packages cost an extra manifest and require us to maintain a public interface, but they let the harness exercise the same API available to Fridgedoor. Revisit the split if using the faux model alone pulls in substantial runner dependencies. The [example type names](../explorations/eval-dependencies.md#where-would-evals-live), directory layout and scenario API remain open.
