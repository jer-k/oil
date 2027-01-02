# What should a sandbox adapter own?

2027-01-01 · [Q116](../questions.md#building-the-first-model-and-tool-loop) · [D32](../decisions/code-mode-executor.md) · [D33](../decisions/executor-recovery.md) · [D38](../decisions/default-sandbox.md)

## A calendar lookup and a grocery approval

An ordinary lookup needs a reply while the program runs. Adding milk to a shared list may need approval tomorrow. The first question is how each engine reaches Oil. The second is how an interrupted program can continue after its original execution environment is gone.

| Engine | How a lookup reaches the host | What happens at a hold |
| --- | --- | --- |
| Blood Lua | The interpreter calls a registered function synchronously through `lua.Host`. | A fixture stopped the VM and kept the hold in the host. Continuing later would need a separate strategy such as replay. |
| BloodJS | An asynchronous host function can record a request and return `.Later`. Once the VM reports `.Waiting`, the adapter can dispatch and supply the answer to `resume`. | A compatible snapshot can retain the waiting JavaScript. The application must supply the host again. |
| Cloudflare Dynamic Workers | JavaScript awaits a proxy method. Workers RPC carries the request to the host while the executor is still running. | Cloudflare’s optional durable runtime records the proposed action and ends the pass. Approval starts a fresh pass of the same source. |

## What we explored

- [Blood Lua host functions](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/pkg/lua/README.md#host-functions) and the [local compiler trial](blood-lua-dispatch.md) explain why an adapter can't store the current capturing callback in a host layer. A borrowed per-program handle worked with a synthetic dispatcher. The real Oil journal remains untested on this path.
- [BloodJS async functions](https://github.com/s4wave/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/README.md#async-host-functions) let the adapter regain control before replying. A disposable Blood 0.0.30 test registered `calendar` with `define_async`, saved the ID and arguments in `js.Host.start`, then returned `.Later`. After `eval` returned `.Waiting`, a capturing callback ran once for soccer. Resuming with the JSON string `"17:00"` produced `Kickoff at 17:00` and no pending IDs. The [snapshot example](https://github.com/s4wave/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/examples/session/session.blood) was a separate trial.
- Cloudflare's [executor interface](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode/src/executor-types.ts#L29-L61) accepts callable providers or connector bindings. The [bare executor runs one pass](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#executor-connectors-and-runtime). [Approval and replay](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#approvals-through-abort-and-replay) are optional runtime features. The [host binding](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode/src/proxy-tool.ts#L393-L437) assigns a sequence number and asks the runtime what to do before calling the connector. The [runtime checks its recorded status](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode/src/runtime.ts#L414-L489) even when JavaScript catches the pause.

## Cloudflare results on local workerd

We expected the read to run once across approval, the write to wait, and a changed request to fail before the connector could act. Four local checks passed.

| Trial | Observation |
| --- | --- |
| Bare executor with a synthetic calendar provider | One RPC called the host with `soccer`. The program returned `Kickoff at 17:00`. |
| Read items, then request adding milk | The first pass paused with zero writes. Approval completed a second pass under the same execution ID. The connector counted one read overall and one creation. |
| Catch the pause on adding eggs, then try to add a note | The runtime still reported a pause. Neither eggs nor the note was written. |
| Include a changing read counter in the proposed title | The first proposal was `milk 1`. The fixture deliberately repeated that read on replay. Approval returned a divergence error and created nothing. |

These runs used Cloudflare's test connector on the laptop. They did not exercise a deployment, a Blood-to-Workers transport, process loss, or parallel tool scheduling. [Cloudflare documents](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#deterministic-replay) how concurrent requests can change arrival order. [Oil’s tool recovery rules](../decisions/tool-recovery.md) still apply when a write may have reached its destination and the reply is missing.

## Reproduce the Cloudflare checks

1. In a disposable directory use Node 26.12.0, Miniflare 5.20261217.1 (workerd 2026-12-17), esbuild 0.28.2 and acorn 8.19.2. Extract `packages/codemode` from [Cloudflare Agents at the tested revision](https://github.com/cloudflare/agents/tree/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode). The package version was 0.5.12. Keep these dependencies outside Oil.
2. Bundle an ES module entrypoint with esbuild, leaving `cloudflare:*` and `node:*` external. Re-export `CodemodeRuntime` and `CodemodeTestHost` from the [test worker](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode/src/runtime-tests/worker.ts). Configure Miniflare with compatibility date 2026-06-11, `nodejs_compat`, a `LOADER` worker loader and both classes as SQLite Durable Objects with matching bindings. Run with only loopback available.
3. For the first trial call `new DynamicWorkerExecutor({ loader: env.LOADER }).execute` with `async () => 'Kickoff at ' + await calendar.lookup('soccer')` and a provider named `calendar` whose `lookup` logs the input and returns `17:00`.
4. For each remaining trial use a fresh named test host. Pass each function below as source, for example `host.run(addMilk.toString())`. Inspect `sideEffects()` before approval. For the first and last functions call `host.approve(result.executionId)` on the same host. Check `executionCounts()`, `sideEffects()` and `passEnds()` against the table.

```js
const addMilk = async () => {
  const before = await items.list_items({});
  const receipt = await items.create_item({ title: "milk" });
  return [before.length, receipt.id];
};

const catchPause = async () => {
  try { await items.create_item({ title: "eggs" }); } catch {}
  try { await items.add_note({ text: "later" }); } catch {}
  return "continued";
};

const changeTitle = async () => {
  const r = await items.read_counter({});
  return await items.create_item({ title: "milk " + r.reads });
};
```

## Decision

Keep a single Oil dispatcher and one adapter per engine. Each adapter translates host requests and replies and drives its own VM. Oil owns call identity, validation, authorization, recording and the decision to stop further calls. A remote adapter would keep the Oil handle on the trusted host and expose a scoped RPC method to the Worker.

For [#7](https://github.com/jer-k/oil/issues/7), try replacing the [inline callback](../../agent/executor.blood) with a borrowed handle for one program. Install the dispatch service alongside the executor. Test Blood Lua and the executor test double against that service. Check the same held call and failed journal write with both. Keep the VM’s ordinary wait for a tool reply inside the adapter. Leave durable continuation to [#18](https://github.com/jer-k/oil/issues/18). [D39](../decisions/sandbox-dispatch.md) records the agreed boundary.
