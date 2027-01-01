# D22 · Conversation, run, turn and step

**Agreed on 2026-12-31** · [Architecture](../architecture.md) · [Q06 and Q104–Q106](../questions.md#before-choosing-an-execution-model)

| Term | Meaning |
| --- | --- |
| Conversation | The single thread belonging to an [agent](agent-lifetimes.md). It can contain many runs. |
| Run | Work the agent accepts and tracks to an outcome. A run can span multiple turns, waits and process restarts. |
| Turn | One model response and the tool calls it requests, if any. |
| Step | A logical operation within a turn, such as one inference or one tool execution. |

## Counting the work

This example predates [D31](code-mode.md). It counts the underlying operations. How to count the enclosing script and describe a model-free [automation](../explorations/automations.md) remains open.

A parent asks Fridgedoor to add milk and check the soccer schedule. The model submits a program that calls both tools. Oil saves the grocery receipt, then [resumes a calendar retry after a restart](../explorations/durable-execution.md).

- **Turn 1** has three steps. The model requests both tools, the grocery tool adds milk and the calendar tool looks up the game.
- **Turn 2** has one step. The model uses the program’s combined result to answer the parent.

That makes one run, two turns and four steps. The calendar lookup took two attempts. Retrying the same lookup leaves the step count unchanged.

## What we explored

Source review on 2026-12-31. No runtime experiment has run.

- [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L94-L101) groups a response and its tools into a turn. Calling the entire turn a step would be simpler, but would obscure which tool finished when another timed out.
- [OpenTelemetry’s GenAI conventions](../explorations/genai-tracing.md) distinguish agent invocation, inference and tool execution. We want to trace each step. The exact mapping across process boundaries remains open.
- [Blood’s scoped tasks](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md#L10-L16) describe how work runs within a process. Oil needs to recognize the same logical work after a restart. That distinction means tracking attempts separately from steps.

Revisit the hierarchy if a concrete operation cannot be described within a turn. How to represent a wait, which facts to persist per step and how to reconstruct pending work remain open.
