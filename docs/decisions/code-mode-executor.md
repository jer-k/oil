# D32 · Make the Code Mode executor replaceable

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q99 and Q116](../questions.md#building-the-first-model-and-tool-loop)

[Code Mode](code-mode.md) is the only path to tools. The application supplies the executor through [Blood dependency injection](dependency-injection.md). Changing where or how a script runs should leave the agent loop, model provider, tool handlers and primary store unchanged.

The executor runs the program in isolation and routes its tool requests back to Oil. Oil checks [permissions](permissions.md), applies run limits, dispatches the actual calls and records their outcomes for [recovery](event-recovery.md) and evals. A remote executor needs a way to call back into that same path. Giving the sandbox credentials to call MCP servers directly would bypass it.

For a calendar lookup, a Lua executor might expose a host function locally. A Cloudflare executor might expose an asynchronous JavaScript method over RPC. Both should reach the same calendar handler with the same requester and checks. The model needs instructions and tool examples that match the selected language.

Choosing one engine would simplify prompting and resumption. Keeping the executor replaceable lets us explore native and hosted execution independently. The cost is that we must account for differences in supported languages, concurrency and recovery. Swapping executors for a new run makes no promise that a suspended program can move between them. Revisit the boundary if an engine forces the loop to understand its VM or transport.

## What we explored

Source review on 2027-01-01. No executor selected or tested.

- [Blood’s Lua host](https://github.com/anomalyco/blood/blob/4590b3b9dba7efeabe9ea24cb996fe2e79b92153/pkg/lua/README.md#L45-L64) supplies named functions through a layer. That revision [lacks coroutines](https://github.com/anomalyco/blood/blob/4590b3b9dba7efeabe9ea24cb996fe2e79b92153/pkg/lua/README.md#L103-L108). How to suspend for approval needs investigation.
- [BloodJS](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/README.md#L197-L226) supports asynchronous host replies. Its [snapshots](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/README.md#L341-L355) require compatible engine builds and omit the host layer.
- [Cloudflare’s executor interface](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode/src/executor-types.ts#L47-L61) accepts code and callable functions. [Dynamic Workers](https://developers.cloudflare.com/dynamic-workers/examples/codemode/) use a Worker Loader binding and Workers RPC. Oil would need a host bridge. Cloudflare’s [approval replay](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#approvals-through-abort-and-replay) lives in the surrounding runtime.

## A check for later

We chose [Blood Lua as the default sandbox](default-sandbox.md) after reviewing the system Lua prototype.

The [first local executor experiment](../explorations/local-code-mode.md) compares the candidates on Blood 0.0.30. The [Blood Lua integration](../explorations/blood-lua-dispatch.md#integrated-results) verifies the [shared dispatcher](sandbox-dispatch.md) with the default executor and the test double.

Run equivalent scripts against a synthetic calendar when there is a second executor. Verify the same handler inputs, permission decisions, recorded calls and returned time. Repeat with access denied and verify the handler never runs. Separately test what happens if the executor disappears while a call is pending. [D33](executor-recovery.md) defines the guarantees to verify.
