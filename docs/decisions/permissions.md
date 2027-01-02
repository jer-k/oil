# D10 · Separate application authorization from agent permissions

**Agreed principle on 2026-12-30** · [Architecture](../architecture.md) · [Tool permissions](../questions.md#tool-permissions)

Oil checks two independently replaceable Blood layers at one point before dispatching a [tool call](tools.md). Application authorization determines whether the requester can perform the action. Agent permissions can further restrict it or require confirmation. A denial from either layer wins. Check both again before resuming a paused call. Full access gives the agent discretion within the authority of the person it acts for. A child who cannot delete a chore cannot get the agent to delete it for them.

## Two questions for one call

1. **Application authorization.** May this person delete this chore in this household? Fridgedoor owns the answer. Role-based access control (RBAC) is one way to express it.
2. **Agent permissions.** Given an authorized action, may the agent perform it on its own, must it ask for confirmation, or must it decline?

| Requester | Application permits deletion | Agent mode | Outcome |
| --- | --- | --- | --- |
| Child | No | Full access | Deny |
| Child | No | Ask before changes | Deny without prompting |
| Parent | Yes | Read only | Deny |
| Parent | Yes | Ask before changes | Confirm this deletion |
| Parent | Yes | Full access | Proceed |

Assume no additional household approval rule. A prompt can confirm an authorized action. If a child wants a parent to act on their behalf, the application would need an explicit delegation flow.

## What we explored

Source review on 2026-12-30. The [2027-01-01 implementation experiment](../explorations/tool-permissions.md) verified the checks and a pre-dispatch recheck with the in-memory store.

- [Pi's tool hook and the Blood approval example](../explorations/permissions.md#what-we-explored) show where Oil could pause or block a call. A combined policy would mean less wiring. Two layers let Fridgedoor reuse the same household rules across agent modes and test each independently. Revisit this if both layers end up duplicating the same decisions.
- [OWASP recommends checking each request](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#validate-the-permissions-on-every-request). Fridgedoor must enforce access at the operation itself, including after a pause. Oil needs a trusted requester identity independent of model-generated arguments. The [current MCP endpoint](../project.md#what-already-exists) still lacks individual member authentication.

The implementation experiment forced a deletion request as a child in full-access mode, then revoked a parent's permission while a call was held. Both trials recorded zero handler invocations. Approval evidence and resumed execution belong to [#17](https://github.com/jer-k/oil/issues/17).
