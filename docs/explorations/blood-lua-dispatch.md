# Can Blood Lua call Oil's dispatcher on Blood 0.0.30?

2027-01-01 · [Issue #7](https://github.com/jer-k/oil/issues/7) · [D38](../decisions/default-sandbox.md) · [D39](../decisions/sandbox-dispatch.md)

The prototype gave the executor a synchronous `ToolRequest -> Option<ToolOutcome>` callback that closed over the conversation, journal cursor and failure state. For a calendar call that requires confirmation, Lua must stop at that call, including inside `pcall`, so the loop can report the committed hold. The same boundary must stop the script when a journal append fails. [System Lua prototype](local-code-mode.md)

## Observations

- In a disposable workspace on Blood 0.0.30, passing a capturing callback to a `lua.Host` layer failed with `second_class_closure`. An `@inline` helper hit the same rejection. Explicitly declaring the callback as a storable `fn(str) -> u64` moved the failure to the call site, where Blood rejected the closure that increments a local counter.
- A separate native fixture supplied a synthetic dispatcher as a Blood service. A fresh `lua.Vm.with_hash_key` used a key from `std.crypto.SipKey.random()` and the package's standard limits. The fixture logged a successful call and a hold, then returned a host `lua.Error` of kind `Limit` on the hold. Lua stopped inside `pcall` with the fixture's error message and the counter stayed at two. This establishes service-to-service dispatch and VM termination for the fixture. Oil's real callback was outside that trial.
- The checkout with the system Lua prototype passed 36 offline native tests, `blood check` and `blood lint` on Blood 0.0.30.

## Checking where the service is installed

On 2027-01-01, review reproduced the callback refusal below. A second question was whether the application could install an executor once and let the loop provide its dispatcher later. Blood 0.0.30 rejected that arrangement with `missing_provider`. The executor layer needs its dispatcher at installation. Moving `needs { Dispatch }` onto the service operation also failed with `not_built_yet`.

A disposable native test used the same package setup and command as the compiler reproduction below. It installed a synthetic registry, a dispatcher using that registry and an executor using the dispatcher in one outer `provide`. Each invocation created a fresh `Program` containing a `std.sync.Mutex<u64>` counter. The executor borrowed the program and supplied it to a `lua.Host` layer. Each host call passed that program to the dispatcher, which incremented its counter. The loop recovered the final count with `Mutex.into_inner` even when execution failed.

To repeat the check, register `tool` and evaluate `tool(); local ok, v = pcall(tool); if not ok then tool() end; return v` in fresh VMs. Start the three counters at 12, 32 and 22. Have the host signal a synthetic hold with `lua.ErrorKind.Limit` when the count reaches 34. The results were 14, a hold and 24. Each counter advanced exactly twice. The third call inside the script never ran. This used synthetic state. A real implementation would need to preserve the original hold or journal failure separately so Oil can distinguish it from a VM budget failure.

## Decision

Jeremy chose the borrowed handle and shared service in [D39](../decisions/sandbox-dispatch.md).

The [sandbox adapter comparison](sandbox-adapters.md) traces the same boundary through BloodJS and Cloudflare, including local approval and replay checks.

The adopted boundary installs Oil’s dispatch service alongside the executor and lets the loop pass a borrowed handle for each program. Oil owns the conversation, journal position and stop reason behind that handle. The executor passes it back when requesting a tool.

The inline callback remains an alternative if Blood Lua exposes an inline host callback API in a future release.

## Oil implementation and isolation

Install `ToolDispatch.Live` alongside `CodeModeExecutor.LocalLua` and the application’s registry, policies and primary store. Use the same primary store for the loop and dispatcher so all events go to one journal. The loop starts a program with a new `ProgramDispatch` handle and lends it to the executor. The shared dispatcher serializes changes to that handle, assigns nested identities and journals each authorized call. A confirmation hold or failed append prevents further dispatch. When the executor returns, the loop recovers the program state and reports the original hold or journal error. [Executor service](../../agent/executor.blood) · [Dispatcher](../../agent/tools.blood) · [Agent loop](../../agent/loop.blood)

The [Blood Lua adapter](../../agent/local_lua.blood) advertises the Lua 5.1 subset and keeps the prototype’s `call_tool(name, input_json)` contract. Success returns JSON text. Tool rejection and handler errors return `nil, code, message`. An empty result string is valid. Each invocation uses a fresh VM with a hash key drawn by the trusted host. The adapter keeps the handle in its host layer and uses an uncatchable VM error to stop execution on a hold or a journal failure.

The interpreter is a pure Blood package with zero capabilities. The program reaches application services through `call_tool` and receives only tool replies from Oil. The embedded VM shares the host process, so an interpreter fault can affect Oil. `lua.Limits.standard()` governs VM steps, depth, tables and tracked allocations. `CodeModeExecutor.LuaWithLimits` accepts host-supplied overrides for each VM it creates. JSON serialization, journal data and tool handlers use host resources outside the VM’s tracked memory. Tool timeouts belong to tool configuration and [#12](https://github.com/jer-k/oil/issues/12) owns run budgets.

## Integrated results

- The double and Blood Lua used the same dispatcher through the real Oil loop. The shared cases covered success, denial, invalid input, unknown tools, handler and execution errors, ordered records, exact confirmation holds, and failed appends at each of the four tool events for an allowed call. Only a failed outcome append reached the handler. Each failure preserved the injected store error.
- The host-stop fixture checked both `pcall` and `xpcall`. Changing the adapter’s fatal error to a catchable host error let Lua attempt a second request and failed the fixture. Removing the journal failure latch caused the double to overwrite the injected store error with a history error, which failed the shared append-cut test.
- A standard VM made 21 calls through Oil. The twenty-first returned a synthetic calendar with over 512 KiB of JSON, which Lua reduced to the final’s starting time. The journal held the tool reply and the model saw the short program result.
- A VM with a 5,000-step trial limit stopped inside `pcall` after committing the first lookup. A fresh standard VM used the same Oil dispatcher in a second run, started at nested ordinal one and completed both calls.
- The JSON round-trip property varied inputs and replies across 1,024 seeds. These are sampled cases. The append-cut test exhausts the four listed journal positions for both adapters. The [existing bounded history check](tool-permissions.md#observations) covers its enumerated prefixes and candidate events. These checks cover the dispatcher boundary. VM correctness and recovery across a process restart require separate evidence.
- A disposable review test ran two programs in one run. To repeat it, script the faux model to request a soccer lookup, a swimming lookup and then a final answer. Set a Lua global in the first program and assert that it is nil in the second. Both first calls had ordinal one, on turns one and two respectively. The final model request contained both results with their original program IDs.
- All 34 tests passed in both native and release builds offline. `blood check` and `blood lint` also passed. A separate consumer built and ran offline using the public Blood Lua layer and shared dispatcher.

The [workspace setup](blood-workspace.md#check-the-workspace-offline) explains the locked Lua package and cache priming. From the Oil root, use the pinned toolchain and keep timeouts on the test runner.

```sh
export BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1 BLOOD_TEST_TIMEOUT_MS=20000
blood pkg fetch
blood test --engine native
blood test --engine native --release
blood test --engine native -k generated --seeds 0:1024
blood check
blood lint
```

Use `--seed N` to replay a reported generated failure. The next experiment after review is the [synthetic MCP adapter](https://github.com/jer-k/oil/issues/8).

## Reproduce the compiler refusal

Use Blood 0.0.30. In a disposable standalone package with `Package { name: "probe" }`, run `blood pkg add lua`. The lock resolves Lua 0.1.0 at Blood tag `v0.0.30`, commit `c28f09053cb2fdabfd3bd6ee6aa8222ad3614309`. An empty `BLOOD_PKG_CACHE` failed to fetch the locked package offline because the Git mirror was absent. One online `blood pkg fetch` populated that cache. The same command then verified the package with `BLOOD_OFFLINE=1` in a fresh network namespace.

Save this in `probe_tests.blood` and run `BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang blood test --engine native --timeout 20`. Expect `second_class_closure` at the hosted evaluation.

```blood
namespace probe

priv layer Bridge(dispatch: str -> u64): lua.Host {
    fn call(name: str, _args: [lua.Value]) -> Vec<lua.Value> {
        [.from_i64(dispatch(name).to_i64())]
    }
    fn print(_line: str) {}
}

priv fn execute(dispatch: str -> u64) -> lua.Value fails { lua.Error } {
    let vm = lua.Vm.new()?
    vm.register_fn("tool")?
    provide { Bridge(dispatch) } {
        vm.eval_with_host("return tool()")?
    }
}

test "bridge calls Oil-shaped closure" {
    let count: u64 = 0
    let result = execute() { _ =>
        count += 1
        count
    }?
    assert result == .from_i64(1) && count == 1
}
```

## What we explored

- Blood's effects guide distinguishes inline callbacks that inherit their caller's services from storable functions with no captures. The compilation failures reproduce that distinction at the Lua boundary. [Blood 0.0.30 effects guide](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/docs/guide/effects.md)
- Blood Lua's package documentation recommends a randomized VM hash key for untrusted input and documents that `ErrorKind.Limit` aborts through `pcall`. The scoped dispatch fixture used both features. [Pinned Blood Lua host guidance](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/pkg/lua/README.md#hash-key-randomization)
- The dispatcher already commits intent, authorization and outcomes before replying. Changing how the VM reaches it must preserve that sequence. [Oil's tool permissions experiment](tool-permissions.md) · [System Lua prototype](local-code-mode.md)
