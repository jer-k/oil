# Who can authorize a tool call?

Source review from 2026-12-30 · [Q53–Q55](../questions.md#tool-permissions) · [D10](../decisions/permissions.md) sets the authority boundary. See the [implementation experiment](tool-permissions.md) for results from the in-memory loop.

The [outer layer supplies tools](../decisions/tools.md). Oil checks application authorization and agent permissions before each call. Together they determine whether to allow the action, deny it or pause for approval.

## One request in three modes

A parent asks Fridgedoor to check the grocery list and add milk if needed. Assume the parent can read and edit the list, and the app has no additional confirmation rule for this write.

| Mode | Read the list | Add milk |
| --- | --- | --- |
| Read only | Allow | Deny |
| Ask before changes | Allow | Show the proposed change and wait for approval |
| Full access | Allow | Allow |

Full access stays within the authority the application gives this agent for this requester. If a child can only read the list, the write is denied in all three modes. A separate household rule requiring approval of the weekly grocery order still applies in full access mode.

## Where the check belongs

An outer layer can hide unavailable tools to guide the model. The loop still needs a check immediately before execution. A single tool might read or write depending on its arguments. Fridgedoor must enforce access to the requested household and list at the operation itself. The [existing MCP endpoint](../project.md#what-already-exists) doesn't establish individual member identity yet.

For an approval that outlives a process, save the exact proposed action, requester, intended approver and call ID. On resume, check current permissions and whether the proposal still matches. Changing the destination list invalidates the old approval. With no user online, a scheduled run could remain pending until the right person responds.

## What we explored

- [Pi's beforeToolCall hook](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/types.ts#L318-L326) can block execution and send an error result back to the model.
- [agent-toolkit's Blood test](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/approval_tests.blood#L78-L156) supplies an approval hook and resumes a pending call. The test exercises an in-memory pause. Oil still needs to explore restarting during that pause.
- The [MCP schema](https://modelcontextprotocol.io/specification/2025-11-25/schema#toolannotations) treats `readOnlyHint` as advisory. An untrusted server's description cannot establish that a tool is safe to run. A conservative starting point is to deny unclassified calls in read-only mode.
- [OWASP's authorization guide](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#validate-the-permissions-on-every-request) recommends validating access on every request. For Oil, test a parent losing edit access after approval but before a resumed call executes.
