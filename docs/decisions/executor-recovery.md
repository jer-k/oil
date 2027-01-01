# D33 · Oil defines recovery guarantees and each executor chooses how to resume

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q16 and Q116](../questions.md#building-the-first-model-and-tool-loop)

The [Code Mode executor](code-mode-executor.md) reconstructs the program using a mechanism it supports, such as deterministic replay or a VM snapshot. Oil owns the [durable history](event-recovery.md), pending approvals and outcomes of nested calls.

On recovery, reuse completed calls and match the pending action to the original request. Before dispatch, recheck [permissions](permissions.md), approval scope, cancellation and remaining limits. A changed basket needs fresh approval. If a write may already have been sent, apply its [recovery rules](tool-recovery.md). A restored program cannot prove that a remote write succeeded.

If the executor cannot safely continue, report the interruption and preserve the evidence. Oil makes no promise that an in-flight script can migrate to another executor or version.

Requiring replay everywhere would give us one recovery algorithm, but every executor would need to reproduce the program’s observations in order. Allowing different mechanisms means testing the same guarantees for each executor. Revisit if we cannot enforce them through the shared tool dispatcher. Defer the API and storage details until implementation.

## Parallel calls on restart

Safe continuation includes preserving the order the script already observed. Suppose it requests the calendar first and chores second. A callback adds chores to a summary before the calendar, then the process dies. After restart the summary must still start with chores. If the program simply waits for both results and uses them by name, the order in which the network replies arrived may never matter.

Use that example as a restart test when an executor supports parallel calls. If the executor cannot preserve what the program observed, apply the interruption rule above. [Q16](../questions.md#building-the-first-model-and-tool-loop) leaves scheduling and conflicting writes for implementation.

## What we explored

Source review on 2027-01-01. The [grocery approval comparison](../explorations/code-mode.md#resuming-a-script-after-approval) is untested.

- [Cloudflare’s approval flow](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#approvals-through-abort-and-replay) reruns the source with recorded results. [Pi’s restart test](https://github.com/earendil-works/pi/blob/0c0e2bfd456dc135594e7dc67c9ac3ca90640d58/packages/durable/test/codemode.test.ts#L239-L253) shows why the order observed by a script matters.
- [BloodJS’s approval example](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/examples/session/session.blood#L50-L57) restores a waiting VM. Its [snapshot format](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/README.md#L348-L355) leaves the Blood host layer out, so Oil must reconnect the correct dependencies.
