# D35 · Upgrade in place and resume compatible work automatically

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q12](../questions.md#before-choosing-an-execution-model) · [Q39](../questions.md#composing-an-agent)

Oil upgrades in place. A long-lived agent can use new code without starting a new conversation. Check compatibility at two points.

1. **Read the history.** Version durable data formats and preserve the original events. Use compatible readers or migrations to [rebuild state](event-recovery.md). If Oil cannot interpret a relevant event, surface the problem and stop recovery of the affected work. Skipping it could hide a cancellation.
2. **Continue the same action.** Preserve saved calls and results. A new model or prompt can apply to future inference. If a required tool disappears, keep the work blocked with a visible reason. When a compatible tool returns, automatically resume eligible work after rechecking approval scope, [permissions, cancellation and limits](suspension-and-resumption.md). No manual release is required.

For example, a parent approves adding milk and eggs while the grocery tool is missing. Restoring the original tool lets Oil add the items if the approval still applies. A replacement that overwrites the list needs a new proposal and approval, even if its name and arguments match.

If a write may already have happened, preserve its [call identity and uncertain outcome](tool-call-identity.md). If a saved script cannot safely continue, [report the interruption](executor-recovery.md). Restoring a dependency does not reopen a cancelled or completed action.

Pinning each run to its original build would simplify some code changes but require keeping old builds available, and remote tools could still change. Upgrading in place costs us compatibility checks and can leave work blocked. Revisit pinning if routine upgrades repeatedly strand runs. Defer migration mechanics, evidence of tool compatibility and repair APIs until implementation.

## What we explored

Source review on 2027-01-01. The [local upgrade trials](../explorations/upgrades.md#a-check-for-later) have yet to run.

- [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L267-L271) wakes blocked tasks when definitions return. [Temporal](https://docs.temporal.io/best-practices/worker#use-worker-versioning-to-safely-deploy-new-workflow-code) illustrates the alternative of pinning executions to worker builds.
- [Blood’s SQL layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L34-L53) provide a SQLite adapter. Oil owns the interpretation of older events. [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/platform/known-issues/#code-updates) can skip intermediate builds, a case we can simulate locally.
