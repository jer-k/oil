# Resuming work after an upgrade

**Explored on 2027-01-01** · [Q12](../questions.md#before-choosing-an-execution-model) · [Q39](../questions.md#composing-an-agent) · [Agreed in D35](../decisions/upgrades.md)

Fridgedoor might keep one conversation for years. Pinning that conversation to the build that created it would make every upgrade harder. A narrower question is whether today's code can safely finish one pending action.

## An approval spans a deployment

On Sunday a parent sees a proposal to add milk and eggs to the shared list. On Monday we change the code and restart Oil against the same SQLite database. On Tuesday the parent approves Sunday's proposal. Assume the write has never been dispatched.

First, can Oil read the relevant history? [D25](../decisions/event-recovery.md) lets Oil rebuild state without running Sunday's model or tools again. An unreadable event that could affect the decision blocks recovery. Skipping it could hide a cancellation.

Then, can Oil carry out the same action? Consider each change independently.

| Monday's change | Expected behavior on Tuesday |
| --- | --- |
| A new default model or prompt | Keep Sunday's saved proposal. A future model call can use the new default. |
| The grocery tool is absent after a rollback | Keep the pending request visible with a reason. The household hasn't cancelled it. |
| The same tool now replaces the entire list by default | Stop. The same name and valid arguments could now erase existing items. Fridgedoor needs to offer a new proposal if it wants to replace the list. |
| The executor cannot restore the saved script | Follow [D33](../decisions/executor-recovery.md). Report the interruption and keep the evidence. |

If the write might already have been sent, [D29](../decisions/tool-call-identity.md) still applies. An upgrade cannot turn an unknown outcome into a fresh request.

## What we explored

Source review on 2027-01-01. No upgrade experiment has run.

- [Temporal Worker Versioning](https://docs.temporal.io/best-practices/worker#use-worker-versioning-to-safely-deploy-new-workflow-code) can pin an execution to its original worker version. For Oil, pinning individual runs would require keeping old builds available. Even an old build could reach a changed remote MCP tool.
- [Pi Durable's blocked tasks](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L267-L271) can become runnable when a definition returns. Its [Code Mode replay](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L475-L479) errors on a changed sandbox fingerprint or Code Mode version. Restoring a missing dependency and resuming an incompatible program are different problems.
- [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/platform/known-issues/#code-updates) can skip intermediate versions while asleep. A local test can exercise the same gap by opening Sunday's database directly with Tuesday's build.
- [Blood's SQL layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L34-L53) give us a SQLite adapter. Oil still needs to interpret older events. The [tool definition](../decisions/tool-definitions.md) governs retry capabilities. Neither a matching schema nor an idempotency hint proves that two tool versions do the same thing.

## A check for later

Start with the same saved proposal in two isolated local trials. Remove the tool, deliver approval, then restore the original tool in one trial and a replacement with changed behavior in the other. Inspect what Oil reports and whether either handler runs. Expect the original tool to run automatically after the usual [checks](../decisions/suspension-and-resumption.md). The replacement must receive no write under the old approval. Repeat the first trial with a cancellation during the outage and verify that restoring the tool leaves the request cancelled.
