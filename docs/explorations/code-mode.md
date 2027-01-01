# Code Mode and nested tool calls

Exploration on 2027-01-01 · [Q99 and Q16](../questions.md#building-the-first-model-and-tool-loop) · [D31](../decisions/code-mode.md) adopted Code Mode exclusively. [D32](../decisions/code-mode-executor.md) makes the executor replaceable.

## One request from the model

> Which evenings this week have both soccer and unfinished chores?

The model could ask for two direct tool calls and compare the full results itself. With Code Mode, the model writes a short program. A sandbox runs the program, calls tools and returns just the conflicts. Here is illustrative JavaScript with invented Fridgedoor methods. Both tools use household-local dates.

```js
const [games, chores] = await Promise.all([
  tools.soccerGames({ week }),
  tools.unfinishedChores({ week })
])
const gameNights = new Set(games.map(game => game.date))
return chores.filter(chore => gameNights.has(chore.dueDate))
             .map(chore => ({ date: chore.dueDate, title: chore.title }))
```

Assume the host supplies `week`. Direct parallel calls could already get both lists in one turn. The benefit here is keeping both raw lists out of model context. A script can also use the first result to choose subsequent calls without asking the model again.

## Where Oil could fit

We initially considered optional direct access. [D31](../decisions/code-mode.md) makes Code Mode the only path to [application tools](../decisions/tools.md). See also [reusing a script next Sunday](automations.md). The model requests one script. When that script calls a tool, the sandbox asks Oil to dispatch it. The [agent](../decisions/agent-concurrency.md) still has one loop.

- Apply [both permission checks](../decisions/permissions.md) to each actual call and its arguments. A child cannot bypass a denied chore deletion by writing JavaScript. Give the script only the host functions it needs and bound execution, output and total nested calls.
- Keep the model's call ID for the script. Each nested call needs a distinguishable identity within that execution, even if the script calls the same tool twice. The model supplies no child IDs. Explore how [saved calls](../decisions/tool-call-identity.md) and [durable facts](../decisions/durable-facts.md) cover this.
- Keep nested calls available for inspection by [evals](../decisions/eval-harness.md). A test should be able to verify that both reads happened, only conflicts reached the model, and a denied write never reached its handler.

This leaves the [opaque tool boundary](../decisions/tool-recovery.md) intact. Oil sees calls routed through its own host functions. If a remote MCP server exposes its own Code Mode tool, Oil can only enforce policy at that outer call unless the server cooperates.

## What we explored

Source review on 2027-01-01. No interpreter, tests or integrations were run.

- [Cloudflare's MCP connector](https://developers.cloudflare.com/agents/tools/codemode/mcp/) exposes existing tools inside a sandbox. Its [durable runtime](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/docs/codemode/runtime.md#L96-L139) can pause for approval and rerun the program against recorded results. It recommends sequential connector calls when approval might pause a script because calls arriving in a different order can break replay.
- [Pi Durable](https://github.com/earendil-works/pi/blob/0c0e2bfd456dc135594e7dc67c9ac3ca90640d58/packages/durable/README.md#L462-L479) runs JavaScript in QuickJS, controls time and randomness and records results before delivering them. Its [restart tests](https://github.com/earendil-works/pi/blob/0c0e2bfd456dc135594e7dc67c9ac3ca90640d58/packages/durable/test/codemode.test.ts#L208-L253) include two parallel calls. Call two finishes first. The script observes that order through callbacks and must see it again after restart. Returning ordinary tool results to the model in request order would not preserve this detail.
- [Codex tool exposure](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tools/src/tool_executor.rs#L18-L96) separates direct, deferred and script access. Its [nested dispatch](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/tools/code_mode/mod.rs#L412-L444) passes a call ID, source cell and cancellation token through the tool runtime.
- Blood ships an early [Lua interpreter](https://github.com/anomalyco/blood/blob/4590b3b9dba7efeabe9ea24cb996fe2e79b92153/pkg/lua/README.md#L45-L63) with a replaceable host layer and [execution limits](https://github.com/anomalyco/blood/blob/4590b3b9dba7efeabe9ea24cb996fe2e79b92153/pkg/lua/README.md#L94-L108). It lacks Lua coroutines. A built-in JavaScript package was [proposed separately](https://github.com/anomalyco/blood/issues/12221).
- [BloodJS](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/README.md#L197-L228) is a third-party JavaScript engine written in Blood. Its injected `js.Host` receives an ID, name and arguments and can reply later. The [approval example](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/examples/session/session.blood#L50-L57) saves a waiting session, closes it, restores it and resolves the outstanding promise. [Snapshots](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/README.md#L341-L355) omit the host layer and depend on compatible engine builds. Verify compatibility, isolation and limits before relying on it.

## Resuming a script after approval

Adopted in [D33](../decisions/executor-recovery.md) on 2027-01-01 · [Q116](../questions.md#building-the-first-model-and-tool-loop) · Defer the mechanism until implementation.

A script reads the dinner plan and asks to add groceries. Oil records the proposed basket and pauses before the write. The process exits. A parent approves the next morning.

- **Replay.** Start the same program again and supply the saved dinner plan when it asks. Stop if it requests a different basket. [Cloudflare’s approval flow](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#approvals-through-abort-and-replay) illustrates this approach.
- **Snapshot.** Restore a compatible VM waiting on the grocery call. [BloodJS’s example](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/examples/session/session.blood#L50-L57) shows how the host can answer a suspended promise.

Oil defines the required outcome and each executor chooses how it continues. Oil must match the pending request, recheck [permissions](../decisions/permissions.md) and require the approved basket to remain valid before dispatch. If safe continuation is unavailable, report the interruption. Never rerun the program blindly. A lost reply after dispatch is a separate [tool recovery](../decisions/tool-recovery.md) problem.

## A question for later

Could Oil export the recorded script and nested calls, inject a fake host, then replay the exact order the script saw? Compare that with restoring a waiting BloodJS session under a fresh host. Either way Oil still needs evidence of any external writes. A VM snapshot alone cannot establish whether a service received a request. Keep [event history](../decisions/event-recovery.md) authoritative for the agent.
