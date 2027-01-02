# D39 · Share one Oil dispatcher across sandbox adapters

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q116](../questions.md#building-the-first-model-and-tool-loop) · [Issue #7](https://github.com/jer-k/oil/issues/7)

Install Oil’s dispatcher as a Blood service alongside the [replaceable executor](code-mode-executor.md). The loop lends the executor a handle for one program. The adapter passes that handle back to the dispatcher on each tool request. The handle stays on the trusted host. Oil owns the conversation, call identities, validation, permissions, journal position and reason for stopping.

Each adapter drives its engine and translates requests and replies. For a calendar lookup, Blood Lua needs a synchronous reply. A future BloodJS adapter could wait for the VM to yield, then resume it with the answer. Both use the same Oil operation. The agent loop needs no VM-specific waiting or resumption API.

If adding milk requires confirmation, Oil records the hold and stops further dispatch for that program. A failed journal append also stops dispatch. Oil must preserve the original reason even if the adapter interrupts the VM or the script catches an error. [D33](executor-recovery.md) governs later continuation. [#18](https://github.com/jer-k/oil/issues/18) will address recovery.

An inline callback would keep the state local to the loop and simplify wiring. Blood 0.0.30 cannot store that callback in the [default sandbox’s](default-sandbox.md) host layer. The service adds wiring and requires us to isolate each program’s state. Revisit the interface if Blood supports inline host callbacks or a remote adapter cannot preserve the same dispatch guarantees.

## What we explored

- On 2027-01-01 the [Blood Lua compiler and wiring trials](../explorations/blood-lua-dispatch.md) reproduced the callback rejection. Installing a dispatcher with the executor and borrowing separate program handles worked with synthetic state. The [shared tests for #7](../explorations/blood-lua-dispatch.md#integrated-results) then verified the real dispatcher with both Blood Lua and the test double.
- On 2027-01-01 the [three sandbox trials](../explorations/sandbox-adapters.md) showed different ways to wait for a tool reply. Cloudflare’s local runtime also replayed a program after approval with one read and one write across two passes. That experiment leaves Oil’s recovery mechanism open.
