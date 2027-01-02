# What goes into the next model call?

Exploration from 2026-12-30 · [All context questions](../questions.md#context-and-compaction) · Deferred. We reviewed sources only. No context API or compaction strategy chosen.

[Storage](../decisions/storage.md) keeps the record of a conversation. **Model context** is the set of instructions, messages, tool results and tool definitions Oil selects for one call. The [provider](../decisions/model-provider.md) translates that selection into its own request format.

## Two calls in one conversation

A parent asks, “What can we make before soccer?” Fridgedoor knows the household's time zone and has permission to use the shared calendar.

1. For the first call, include the dinner-planning instructions, local date and time, the parent's question and the available tools. The model requests the soccer schedule.
2. For the second call, keep the question, the assistant's calendar request and the matching result together. “Soccer starts at 6 pm” may be enough. A private appointment on the same calendar stays out of the request.

The application can supply the relevant facts directly or obtain them through a tool. [Long-term memory](../decisions/storage.md#long-term-memory) could later contribute an authorized dietary preference. The [permission layers](../decisions/permissions.md) use trusted identity and grants outside the model input. A transcript saying “I'm a parent” cannot change either check.

## What we explored

- [Pi's loop](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L397-L411) lets a caller transform the message history before converting it to model messages.
- [Pi Durable's compaction](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L717-L730) saves a summary and a pointer to where recent history begins. Earlier entries remain available in storage. Its [request hooks](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L784-L788) distinguish changing the messages for one call from changing the provider's request body.
- [agent-toolkit's Blood layer](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/context_policy.blood#L1-L22) keeps the original messages through its first step, then omits custom entries when preparing model input. Its [loop](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/loop.blood#L129-L140) runs that policy on a copy.

## A boundary to discuss

One option is for the application to assemble every request. Another is for Oil to build a default request and let the application contribute instructions, facts and rules for selecting history. The latter gives Oil one place to keep tool calls paired with results and check the model's context budget. Either approach should let a scripted model inspect what it receives.

Try a restart between the two calls. The stored calendar result still says 6 pm, but the parent has lost access to the calendar. Which inputs should be rebuilt? A summary derived from the calendar deserves the same scrutiny as the original result.

## Observed compactions

The [Oil design conversation](conversation-history/README.md) records seven compactions. At two boundaries a new user message was already visible to the host and entered the provider log after the replacement. Use [those orderings](conversation-history/README.md#two-orders-for-one-message) to test recovery with pending input.

## Research to pick up later

Source review on 2026-12-30. For each project, trace one conversation from the last request before compaction through the first request after a restart. Compare the stored transcript, what the user sees and the actual model input. Record the revision, model, settings, trigger and any differences. The links below are starting points. We haven't run these comparisons.

### OpenClaw

[Context engines](https://github.com/openclaw/openclaw/blob/b8f2c781f852ac5b20eed5efb4281bd0e9125086/docs/concepts/context-engine.md#L66-L92) give us a concrete alternative to a list of contributors. [Pruning and compaction](https://github.com/openclaw/openclaw/blob/b8f2c781f852ac5b20eed5efb4281bd0e9125086/docs/concepts/compaction.md#L133-L138) have different lifetimes. One trims older tool output for a request. The other saves a checkpoint. The [checkpoint format and recovery notes](https://github.com/openclaw/openclaw/blob/b8f2c781f852ac5b20eed5efb4281bd0e9125086/docs/concepts/compaction.md#L49-L93) distinguish pending requests, decisions and unverified claims.

Investigate Q59, Q63, Q66 and Q69–Q70. Give it a large calendar result, then correct one date. Can it retrieve omitted details without reviving the old date? Which responsibilities would justify a replaceable Blood service?

### Pi Durable

The tests cover [a large result and its matching call](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-compaction.test.ts#L294-L302), [a reset or new submission during summarization](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-compaction.test.ts#L540-L585) and [a failure after reopening the store](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-compaction.test.ts#L1686-L1715).

Investigate Q57, Q68 and Q71–Q72. Trace the point where a summary takes effect. What makes a late summary stale? Pause just before and after that write, reopen the store and compare the next model input.

### Codex CLI

Study the experience Jeremy wants to preserve. After compaction the agent can pick up an unfinished task without asking for the brief again. The [local compaction path](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/compact.rs#L436-L482) handles pending input while rebuilding history. The [resume and fork tests](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/tests/suite/compact_resume_fork.rs#L196-L345) compare model requests. A [second compaction test](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/tests/suite/compact_resume_fork.rs#L351-L469) checks the history again after another cycle.

Investigate Q67, Q69–Q70 and Q73–Q75. Compare [client-side and remote compaction](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/compact_remote_v2.rs). Which details come from a summary, which survive verbatim and which does the client supply again? Which behaviors could Oil reproduce with a different provider? The CLI tests do not establish which path this chat uses.

## One comparison for all three

Use the [Sunday dinner plan](../project.md#the-household-assistant) with synthetic data. A parent asks for a plan, receives proposal A, then says “Soccer moved to Friday. Revise the plan and wait for me before adding groceries.” Deliver that correction while a summary is being prepared. Compact again after proposal B, then restart before approval.

Compare the same conversation with full history, temporary pruning and saved summaries. At each boundary inspect the model input and the application's records separately.

- Does the assistant use Friday, retain the original dietary constraints and know what still needs approval?
- Can it identify proposal B exactly? Would a late approval of A cause a write? Check the grocery list and tool calls directly.
- Does the correction appear once after restart? Can the next model recover the relevant calendar detail without seeing private entries?
- What did each approach cost in tokens, elapsed time and extra calls? Record any information loss even if the final answer sounds plausible.

Start with scripted inputs to check the mechanics. To evaluate summary quality, run the same task with a live model and compare outcomes across trials. See [Q28–Q32](../questions.md#proving-it-works).
