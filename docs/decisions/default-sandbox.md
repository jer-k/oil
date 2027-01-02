# D38 · Use Blood Lua as the default Code Mode sandbox

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q116](../questions.md#building-the-first-model-and-tool-loop) · [Issue #7](https://github.com/jer-k/oil/issues/7)

Start with the Lua interpreter distributed with Blood. Keep the [executor replaceable](code-mode-executor.md) through a Blood layer. The model should receive the language subset and bindings of the installed executor. Oil still owns the [dispatcher](code-mode.md) and [permissions](permissions.md).

This lets the harness use the interpreter supported by the pinned toolchain without depending on a particular Linux installation. The package implements a Lua 5.1 subset and is marked early. An embedded VM shares Oil’s process. Revisit the isolation boundary if a workload needs operating-system enforcement or if an interpreter fault can prevent the host from continuing.

## Limits

Use `lua.Limits.standard()` for VM steps, call depth, tables and tracked memory. Let the application or an eval trial supply overrides through the executor layer. Keep the test runner’s timeout separate so it can stop a hung test without imposing a deadline on real programs.

[D15](execution-limits.md) assigns run budgets to the application and the Oil loop. [Issue #12](https://github.com/jer-k/oil/issues/12) covers their enforcement across programs and restarts. Leave individual tool timeouts to tool configuration. Remove the prototype’s extra time, call-count and payload caps. A calendar lookup may return a large dataset for a script to reduce to a few conflicts. Measure host allocations separately before deciding whether that boundary needs additional protections.

## What we explored

- On 2027-01-01, the [local executor experiment](https://github.com/jer-k/oil/blob/094c84752703abdd6583a3ae1ef30552f9e5c2ca/docs/explorations/local-code-mode.md) demonstrated a separate Lua 5.4 process with OS limits. Its launcher depends on specific executables and library paths. It remains evidence from a prototype.
- On Blood 0.0.30, `BLOOD_OFFLINE=1 blood pkg show lua` lists [the VM and host interface](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/pkg/lua/README.md#host-functions). A disposable native test of the package on 2027-01-01 used `lua.eval` with its standard limits. `local s = string.rep('a', 512 * 1024); return #s` returned 524288. `pcall(function() while true do end end); return 'continued'` stopped with `ErrorKind.Limit`. A fresh evaluation of `return 1 + 1` returned 2. These checks exercised the interpreter alone. The subsequent [Oil integration test](../explorations/blood-lua-dispatch.md#integrated-results) exercised a large tool result through the dispatcher.
- A second native test on the same date registered a synthetic `calendar` function through `lua.Host`. It returned a string of 524,288 ASCII bytes. With `lua.Limits.standard()`, `local s = calendar(); return #s` returned 524288. A loop summing 1 through 10,000 stopped in a VM set to 500 steps and returned 50005000 in the standard VM. This demonstrates separate test settings and a large host value. Oil’s full tool path was outside this test.
