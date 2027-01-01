# What can a tool promise after a lost reply?

Exploration on 2026-12-31 · [Q01–Q04](../questions.md#what-can-oil-promise) · [Q19](../questions.md#building-the-first-model-and-tool-loop)

A tool is an operation the model can request. Its effect is the change it may cause outside Oil. A receipt is evidence of that change. A tool result is what the loop gives the model. Those facts can become available at different times.

## The same timeout, three different answers

Fridgedoor accepts an approved selection of groceries. Oil saves the exact request and sends it. The reply disappears. Now vary only the service behind the handler.

| What the service guarantees | What Oil could do |
| --- | --- |
| An exact retry under the original key returns the stored receipt if the write already happened. | Send the saved request again while that guarantee holds and a retry is still permitted. |
| A lookup can identify the original operation. | Recover a confirmed result. Repeat only if absence is conclusive, the old attempt cannot still commit and retry is allowed. |
| Neither guarantee is available. | Preserve the uncertainty and ask for resolution. Seeing milk on the list cannot establish who added it. |

The first two guarantees can coexist. A lookup can recover a receipt without creating a new write. An exact retry can create the write if it never arrived. That difference matters if someone cancels while Oil is offline. [Cancellation](../decisions/cancellation.md) bars a new attempt even if the service deduplicates it. Whether a separate lookup is permitted still depends on authorization.

## What MCP already covers

Specification review on 2027-01-01. A simple option for Oil is to use the [existing step](../decisions/execution-vocabulary.md#counting-the-work) and its call identity. Under [D31](../decisions/code-mode.md), a single model call can enclose several tool calls. Reuse a recorded result. If the outcome is unknown, consider retrying the same tool with the saved arguments when a trusted server declares it read-only or idempotent and [policy](../decisions/retry-policies.md) permits. Otherwise preserve the uncertainty. A fresh model call with identical arguments is a separate step.

[MCP annotations](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) describe the effect of repeating the same arguments. For example, marking a chore complete twice can leave it complete even if the second response says “already complete.” [Server trust matters](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#tool).

The [JSON-RPC request ID](https://modelcontextprotocol.io/specification/2026-07-28/basic#requests) matches an individual request to its response. [MCP tools/call](https://modelcontextprotocol.io/specification/2026-07-28/schema#calltoolrequestparams) has no standard field that makes the server deduplicate by model tool call ID. If the tool accepts an idempotency key as an argument, reusing the saved arguments preserves it.

## A boundary to discuss

[D27](../decisions/tool-recovery.md) settles the scope of recovery at the tool call. [D28](../decisions/tool-definitions.md) makes the tool definition authoritative. [D29](../decisions/tool-call-identity.md) settles retry identity for the initial design.

- **Oil** tracks attempts against the saved step and nested call identity. A second call gets its own step.
- **The tool definition** supplies any conditions on retrying or looking up a receipt. Any key supplied as a tool argument survives with the original request. The service enforces those guarantees.
- **The model** can propose a selection and explain the outcome. Recovery can reuse the approved request directly. If the review went stale, Fridgedoor requires a fresh review and confirmation.

For now, try asking what a tool changes, whether repeating the same operation is safe and what evidence can resolve an unknown outcome. Compare independent answers to a single classification. Defer the API. A useful counterexample is a tool that both adds groceries and sends a notification. A receipt for one write says nothing about the other.

## What we explored

Source review on 2026-12-31. No new runtime test. See [the local Threads tests](threads.md#what-the-tests-demonstrated) and [the lost receipt exercise](lost-receipt.md).

- Fridgedoor’s [dinner skill](https://github.com/jer-k/fridgedoor/blob/fc678d92b2b62875ca5fbb64e95a6508009727d8/apps/mcp/skills/plan-dinners/SKILL.md#L10-L11) and [MCP tool definition](https://github.com/jer-k/fridgedoor/blob/fc678d92b2b62875ca5fbb64e95a6508009727d8/apps/mcp/src/tools/dinners.ts#L42-L66) teach the caller to keep the original arguments. The [server test](https://github.com/jer-k/fridgedoor/blob/fc678d92b2b62875ca5fbb64e95a6508009727d8/apps/server/test/dinners/week-groceries.test.ts#L303-L327) checks an exact retry after list deletion and a conflicting retry with reordered selections.
- [MCP tool annotations](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/schema/2025-11-25/schema.ts#L1095-L1137) are hints. Idempotency alone does not promise a receipt, a lookup or a particular retention window.
- [Threads](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/settle.ts#L27-L149) checks deduplication windows and whether a negative lookup is final. [Blood’s effects guide](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/effects.md#L3-L25) explains how a function declares needed services and possible failures. Oil could use those services to inject each behavior above. A declared timeout cannot establish whether a remote write committed.
