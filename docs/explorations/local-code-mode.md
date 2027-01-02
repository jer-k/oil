# Can a local Code Mode program use the existing dispatcher?

2027-01-01 · [Issue #7](https://github.com/jer-k/oil/issues/7) · [D31](../decisions/code-mode.md) · [D32](../decisions/code-mode-executor.md) · [D33](../decisions/executor-recovery.md) · [Q116](../questions.md#building-the-first-model-and-tool-loop)

This note records the system Lua prototype. [D38](../decisions/default-sandbox.md) selects Blood Lua. The [dispatch experiment](blood-lua-dispatch.md) identifies the compiler constraint at Oil's callback boundary.

## Engine comparison

We used Blood 0.0.30 on Jeremy's x86-64 Linux laptop. The engine comparisons used disposable workspaces and synthetic data.

| Candidate | What we ran | Implication for Oil |
| --- | --- | --- |
| Blood's Lua 5.1 subset | `blood pkg show lua` listed the API. The first offline add lacked the Git mirror. A normal add resolved Lua 0.1.0 from the pinned Blood tag, after which an offline native test returned a fixture through `lua.Host` and stopped a loop inside `pcall` with a limit error. | The VM and host layer work on the pinned compiler. This probe ran in process. Providing a separate process boundary would still require a worker and a callback transport. |
| BloodJS at `768986be` | `BLOOD_OFFLINE=1 blood check` passed after fetching the source. Blood built `session.main` offline, and the executable ran in a network namespace with only loopback. The fixture restored a pending approval and returned `"paid 10"`. | The example confirms compiler compatibility and the asynchronous reply interface. Oil would still need its own dispatch bridge and process boundary. |
| System Lua 5.4.9 | We launched `/usr/bin/lua5.4` behind Bubblewrap 0.13.1 with an empty environment, a read-only root containing the interpreter and its libraries, and inherited resource limits from util-linux 2.42.4. The same launcher passed the Oil tests below. | A separate worker and synchronous pipes give the first executor a process boundary with no additional Blood package to fetch. |

The prototype uses system Lua 5.4. It starts a fresh process for each program. The shared executor service advertises `CodeModeInterface { language, bindings }`. Oil commits the advertised interface with the inference intent and passes it to the model provider with the conversation messages. The interface describes the binding. Application instructions supply the tool names and their input conventions.

## Binding and dispatcher contract

This fixture looks up soccer in a synthetic calendar and returns the JSON text from the tool. A program can use any returned value to decide its next call.

```lua
local value, code = call_tool("calendar.lookup", [["soccer"]])
if value then return value end
return "Calendar lookup failed (" .. code .. ")"
```

`call_tool(name, input_json)` accepts a registered name and one JSON value as UTF-8 text. It returns JSON text on success. A rejection or handler failure returns `nil, code, message`. Rejection codes are `unknown_tool`, `invalid_input`, and `denied`. Handler codes have the prefix `handler:`. The program returns one UTF-8 string as its result. This binding uses JSON text on both sides, so Lua table and numeric conversions are outside the first contract.

The parent parses the request and uses the existing [dispatcher](https://github.com/jer-k/oil/blob/094c84752703abdd6583a3ae1ef30552f9e5c2ca/agent/tools.blood) callback. Oil assigns the nested identity, validates the input, checks the trusted requester's application authorization and the agent's permissions, and records the outcome before replying. If confirmation is required or a journal append fails, the executor terminates the worker while it is waiting for a reply. Lua receives no reply for that call, even inside `pcall`. The [loop](https://github.com/jer-k/oil/blob/094c84752703abdd6583a3ae1ef30552f9e5c2ca/agent/loop.blood) reports the saved hold or the journal error to the host.

## Sandbox and limits

The [launcher](https://github.com/jer-k/oil/blob/094c84752703abdd6583a3ae1ef30552f9e5c2ca/agent/local_lua.blood) starts with an empty environment and closes inherited descriptors above stderr before Bubblewrap runs. Bubblewrap starts a new session, requires user, IPC, PID, network and UTS namespaces, disables further user namespace creation, and drops capabilities from the payload. The read-only worker root contains the interpreter, the dynamic loader and four shared libraries. It has no host application files, devices or procfs. The worker exposes selected Lua base functions plus `math`, `string`, `table`, and `utf8`. It compiles text only and withholds process, I/O, module loading, debug and bytecode-dump facilities. The trusted bootstrap alone owns the pipes.

| Limit | Enforcement |
| --- | --- |
| 16 KiB each for source, output and individual bridge payloads | Parent and worker check the lengths. The parent checks UTF-8 and parses a complete JSON input before calling Oil. |
| At most 16 calls through the Oil callback | The parent stops before dispatching a seventeenth request, including a request Oil would reject. |
| 100,000 counted Lua instructions | The worker checks every 1,000 VM instructions and terminates the process at the cap. |
| 1 CPU second and 64 MiB of address space | Linux limits apply to the child processes. The launcher also disables core dumps and regular-file growth. |
| 5 seconds of worker wall time | An external watchdog terminates the launcher, and Bubblewrap's parent-death handling cleans up the sandbox. Pipe operations also have deadlines. |

The worker limits cover parsing and execution in the child and the bytes crossing the bridge. Tool handlers execute in the Oil process. Their calls can outlast the worker deadline, and the dispatcher can record an already-started handler's outcome. The dispatcher can also retain a larger tool response in the journal before serialization hits the bridge cap. [Issue #12](https://github.com/jer-k/oil/issues/12) owns run-wide limits and usage accounting.

The tested host layout uses Bash, GNU `timeout`, util-linux `prlimit`, Bubblewrap, and the Lua 5.4 executable and glibc libraries at the paths in the launcher. The layer is explicitly installed by the host. When sandbox setup fails, the executor returns `Unavailable` or a startup deadline error without starting the program elsewhere. The security boundary relies on the local kernel and the installed runtime binaries. It is scoped to this local host. Each execution starts fresh. A held program remains in Oil's history for later approval and recovery work.

## Observations and reproduction

- The same dispatcher contract ran through the double and the Lua worker. It verified allowed results, unknown tools, invalid inputs, permission denial, a handler error, a script error, a held call and the 16-call cap. It also checked nested ordinals, policy inputs, the interface received by the model and the committed program result.
- Review reproduced a five-second stall for empty source and empty tool error messages. The Lua worker called `read(0)` after reading the frame header, which checks for EOF on the open pipe. The worker now returns empty payloads directly from the header. Regression tests verify that empty source reaches result validation, an empty result string succeeds, and Lua receives empty messages for both handler failures and invalid-input rejections. [Lua 5.4 file reads](https://www.lua.org/manual/5.4/manual.html#pdf-file:read) · [Regression tests](https://github.com/jer-k/oil/blob/094c84752703abdd6583a3ae1ef30552f9e5c2ca/agent/local_lua_tests.blood)
- The [local executor tests](https://github.com/jer-k/oil/blob/094c84752703abdd6583a3ae1ef30552f9e5c2ca/agent/local_lua_tests.blood) exercised all four nested append cuts from request through outcome. Only the outcome cut reached the handler, each cut returned the injected store error, and the second call stayed unrecorded. The held script and the append-cut script both used `pcall` around the first operation that stopped the program.
- The tests verified the launcher drops a synthetic inherited descriptor and environment value, the sandbox root excludes host files and rejects writes, the VM has fresh globals, and a disabled process capability prevents execution. Oversized source and result, invalid UTF-8, invalid JSON, an infinite loop and a 128 MiB allocation attempt returned structured failures. Two trusted bootstrap fixtures checked the OS limits independently of Lua's hook. One consumed its CPU budget and the other signaled it had started and blocked on input until the wall watchdog fired.
- The generated test passed 1,024 seeds. It varies JSON values and reply lengths, including escaped newlines, Unicode, nested values, and bodies large enough to cross pipe reads. These are sampled runs. The existing [bounded history checks](tool-permissions.md#observations) cover the dispatch state transitions within their listed prefixes and candidates. The Lua VM and restart behavior are outside those bounds.
- A separate Blood consumer built offline and ran a short Lua program through the public executor layer in a network namespace with only loopback.

The paths and launcher dependencies described here belong to the prototype. The [Blood Lua implementation](blood-lua-dispatch.md#oil-implementation-and-isolation) has its own setup and reproduction steps.

Check out the [prototype revision](https://github.com/jer-k/oil/commit/094c84752703abdd6583a3ae1ef30552f9e5c2ca) in a disposable worktree and run from its workspace root. To repeat the offline run in a fresh network namespace, start `unshare -Urn sh` and set `XDG_CACHE_HOME` to a fresh directory outside the checkout. Use `--skip-tag local-lua` to run the core suite on a machine without this launcher layout. Replace the seed range with `--seed N` to replay a reported failure.

```sh
export BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1
blood test --engine native
blood test --engine native -k 'local Lua handles empty' -k 'local Lua receives empty'
blood test --engine native -k 'generated' --seeds 0:1024
blood check
blood lint
```

## What we explored

- Blood's Lua package offers injected host functions, a step budget and tracked VM memory. The pinned test exercised a fixture callback and an uncatchable limit. [Blood Lua README at the pinned revision](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/pkg/lua/README.md#host-functions)
- BloodJS offers a host-managed waiting state that survives a compatible snapshot. The bundled session example reproduced that flow with a synthetic cart. [BloodJS session example at the tested revision](https://github.com/s4wave/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/examples/session/session.blood)
- Lua supports a text-only chunk with a supplied environment. Bubblewrap establishes the namespaces and root, and Linux enforces the process resource limits. Bubblewrap can forward inherited descriptors, which is why the launcher closes them first. [Lua 5.4 `load`](https://www.lua.org/manual/5.4/manual.html#pdf-load) · [Bubblewrap usage](https://github.com/containers/bubblewrap/blob/v0.13.1/README.md) · [Bubblewrap payload launch](https://github.com/containers/bubblewrap/blob/v0.13.1/bubblewrap.c#L3475-L3548) · [Linux resource limits](https://man7.org/linux/man-pages/man2/getrlimit.2.html)
- The permissions experiment established the two-policy callback and the journal-failure latch. We reused those boundaries for a real worker, including the exact saved hold. [Tool permissions experiment](tool-permissions.md) · [Shared dispatcher contract](https://github.com/jer-k/oil/blob/094c84752703abdd6583a3ae1ef30552f9e5c2ca/agent/permissions_tests.blood)
