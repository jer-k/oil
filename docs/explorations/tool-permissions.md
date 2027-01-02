# Can a nested tool call act with someone else’s authority?

2027-01-01 · [Issue #6](https://github.com/jer-k/oil/issues/6) · [D10](../decisions/permissions.md)

## Setup and expectation

The faux model submits a program to an executor double, which asks to delete a synthetic household chore. The application supplies the requester when it starts the run. For a child in full-access mode, the prompt, model call ID and tool input can all claim that the child is a parent. Both policies should still receive the child’s identity. The application denies deletion and the handler stays idle.

In a second trial, the parent has delete access and the agent requires confirmation. The loop should hold the exact call before recording a handler attempt. The executor double keeps calling and returns a failure. The saved program should still be pending with its original call. Recheck that call after revoking the parent’s access and verify denial, zero handler invocations and a chore that still exists.

A regression trial starts two runs in one conversation with different trusted requesters. The second run holds its second calendar lookup on its second turn. Each lookup has a distinct input. Both policies should receive the requester and arguments for each dispatch and receive the held lookup’s exact facts again at recheck. Only the first requester’s allowed lookup should reach the handler.

## Observations

- The [policy tests](../../agent/permissions_tests.blood) passed both household trials and all nine application and agent decision pairs through the real loop. Both policies received the registered definition and exact validated JSON. Unknown tools and invalid inputs exited before either policy. The held call blocked further dispatch and inference. The recheck rejected a different call ID, kept the original requester and arguments, and returned the current denial.
- The [append failure tests](../../agent/tool_dispatch_tests.blood) cut each of 11 appends from the first nested request through the enclosing program result. A separate cut at the confirmation decision verified that both policies ran and the store returned the injected failure, leaving only the request and zero attempts. The executor saw the halt and the committed prefix remained rebuildable.
- The generated policy sequence test passed 1,024 sampled seeds. It varied program length, inputs and policy decisions, and checked observed checks, outcomes and handler inputs up to the first hold. The existing nested dispatch, loop and faux model sweeps also passed 1,024 seeds each.
- The bounded nested history test covered 408 combinations of 17 listed prefixes and 24 candidate events. It checked reconstruction and store enforcement, including dispatch before a policy decision, duplicate or mismatched records, and attempts to finish a held program. The count is exhaustive over the listed prefixes and events.
- Six disposable changes each failed a targeted test. The first three ignored the application’s denial, substituted the claimed parent identity for the child, and returned the old policy decision at recheck. The shared-conversation trial also failed when dispatch used the first run’s requester or when recheck used the first turn or first nested call. The failure was an assertion on the recorded policy input in each indexing case.
- All 25 native tests, check and lint passed with a fresh cache and only loopback available.

## Interfaces and limits

[`run(prompt, requester)`](../../agent/loop.blood) takes a host-supplied `RequesterId` and saves it on the run. The two required [Blood services](../../agent/permissions.blood) check current application authorization and agent permissions independently. For each known, validated call, Oil commits both decisions in a `ToolPolicyChecked` event. Either denial completes the tool step as rejected. Otherwise either confirmation requirement holds the run at that call. Two allows permit recording the attempt before invoking the handler. The application owns authorization at the operation itself.

The callback signals `ConfirmationRequired(call)` to the executor, and the loop reports the same hold to its caller. [`recheck_pending_tool(call)`](../../agent/permissions.blood) reads the committed call and asks both current policies again using the saved definition, input and requester. The recheck is read-only. [#17](https://github.com/jer-k/oil/issues/17) owns approval evidence and dispatch after a hold. This experiment uses an in-memory store and synchronous executor double. Host authentication, crash recovery, approval routing, script execution and MCP need their own checks.

## Reproduce

Run from the workspace root with Blood 0.0.30. To repeat the network-isolated check, start `unshare -Urn sh` with a fresh `XDG_CACHE_HOME` outside the checkout. Replace `--seeds 0:1024` with `--seed N` using the seed reported on failure.

```sh
export BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1
blood test --engine native
blood test --engine native -k 'across runs and rechecks'
blood test --engine native -k 'generated policy sequences' --seeds 0:1024
blood test --engine native -k 'generated nested calls' --seeds 0:1024
blood test --engine native -k 'loop records generated program' --seeds 0:1024
blood test --engine native -k 'faux model follows generated' --seeds 0:1024
blood check
blood lint
```

## What we explored

- [D10 and the permissions source review](permissions.md) motivated checking each call at execution time. The chore fixture verified that authority comes from the host and can change while the call waits.
- [Blood’s effects guide](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/docs/guide/effects.md) explains service layers and how inline callbacks inherit dependencies. Oil uses those facilities so the same dispatcher can see current policy implementations while the executor only sees the callback. The test replaces application authorization for the recheck.
- The [tool dispatch experiment](tool-dispatch.md) established the nested call identity and append fault fixture. Oil now uses the same identity to bind the committed policy check and subsequent recheck to the prospective call. The next experiment is the first local [Code Mode executor](https://github.com/jer-k/oil/issues/7), including how it stops on a held callback.
