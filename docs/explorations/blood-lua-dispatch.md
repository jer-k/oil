# Can Blood Lua call Oil's dispatcher on Blood 0.0.30?

2027-01-01 · [Issue #7](https://github.com/jer-k/oil/issues/7) · [D38](../decisions/default-sandbox.md) · [D32](../decisions/code-mode-executor.md)

Oil gives the executor a synchronous `ToolRequest -> Option<ToolOutcome>` callback. The callback closes over the conversation, journal cursor and failure state. For a calendar call that requires confirmation, Lua must stop at that call, including inside `pcall`, so the loop can report the committed hold. The same boundary must stop the script when a journal append fails. [Executor service](../../agent/executor.blood) · [Agent loop](../../agent/loop.blood)

## Observations

- In a disposable workspace on Blood 0.0.30, passing a capturing callback to a `lua.Host` layer failed with `second_class_closure`. An `@inline` helper hit the same rejection. Explicitly declaring the callback as a storable `fn(str) -> u64` moved the failure to the call site, where Blood rejected the closure that increments a local counter.
- A separate native fixture supplied a synthetic dispatcher as a Blood service. A fresh `lua.Vm.with_hash_key` used a key from `std.crypto.SipKey.random()` and the package's standard limits. The fixture logged a successful call and a hold, then returned a host `lua.Error` of kind `Limit` on the hold. Lua stopped inside `pcall` with the fixture's error message and the counter stayed at two. This establishes service-to-service dispatch and VM termination for the fixture. Oil's real callback was outside that trial.
- The existing Oil checkout passed 36 offline native tests, `blood check` and `blood lint` on Blood 0.0.30. These tests exercise the system Lua prototype. Integration with Oil's real dispatcher, the large-payload trial, and the per-trial limit checks remain pending for Blood Lua.

## Decision needed

One option is to pass dispatch through a scoped Blood service. The loop would give that service ownership of the pending tool-call state for an invocation, and `lua.Host` would call it synchronously. For the calendar hold, the service would hand the loop the same saved call and prevent another dispatch. This changes how executor layers receive dispatch and where the journal cursor lives. The fixture verifies the host-service path. The executor and loop wiring would still need a shared contract test.

Another option is to retain the inline callback contract and wait for a Blood Lua API that accepts an inline host callback. The current `lua.Host` layer takes storable state and the published package API offers no inline host callback entry point. No change to the executor boundary was adopted in this experiment.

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
