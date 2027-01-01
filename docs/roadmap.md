# Building Oil

Start with [issue #1](https://github.com/jer-k/oil/issues/1) and work through the first four issues one at a time. The first milestone ends with a scripted model completing a conversation offline. Later milestones add real tools, a restartable process and independent evidence that recovery worked.

Use [GitHub issues](https://github.com/jer-k/oil/issues?q=is%3Aissue+sort%3Acreated-asc) for status and [milestones](https://github.com/jer-k/oil/milestones) for the larger goals. The order below is a recommendation. “Builds on” identifies the earlier examples a task uses. Independent experiments can proceed when their inputs are ready. A blocked live sign-in, for example, need not delay offline context tests.

## Picking up an issue

1. Read the [handoff](../AGENTS.md), then follow the issue’s links to the relevant [decisions](decisions.md), [questions](questions.md) and research. A decision records an agreement. A question may include an answer or mark an open choice. A proposed test still needs evidence.
2. Identify the smallest observable result. Check what the current checkout and local Blood toolchain actually support. Use synthetic household data. Keep application rules in Fridgedoor and general runtime behavior in Oil.
3. Record what you tried, how to reproduce it, what surprised you and what remains uncertain. Link evidence from the issue. Agree on consequential changes with Jeremy and update the decision log and architecture map when appropriate.

## Why this order

Start with a model that can inspect its input and a store that can expose its writes. That makes ordering errors easy to see. Add a real executor and local MCP next, then repeat the recording tests with SQLite and a real process restart. Use the resulting failure cases to shape the eval harness. Live inference, long conversations and household scheduling each introduce new variables, so the baseline stays offline. The final milestone collects independent investigations. It does not commit Oil to hosted deployment or reusable automations.

## [01 · First offline agent loop](https://github.com/jer-k/oil/milestone/1)

Start with a reproducible Blood workspace. Stop when the same loop can answer directly or return a Code Mode fixture to a scripted model, with both paths recorded in memory. No credentials or network required for tests.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#1](https://github.com/jer-k/oil/issues/1) | Set up a reproducible local Blood workspace | Start here |
| [#2](https://github.com/jer-k/oil/issues/2) | Record one model step in an in-memory primary store | [#1](https://github.com/jer-k/oil/issues/1) |
| [#3](https://github.com/jer-k/oil/issues/3) | Complete a direct answer with an injectable faux model | [#2](https://github.com/jer-k/oil/issues/2) |
| [#4](https://github.com/jer-k/oil/issues/4) | Complete the soccer lookup through a Code Mode test double | [#3](https://github.com/jer-k/oil/issues/3) |

## [02 · Tools through Code Mode](https://github.com/jer-k/oil/milestone/2)

Run a real, isolated calendar program against a native handler and a local MCP fixture. Show that authorization, dependency substitution and call tracking survive the switch.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#5](https://github.com/jer-k/oil/issues/5) | Dispatch nested tools with distinct identities and replaceable dependencies | [#4](https://github.com/jer-k/oil/issues/4) |
| [#6](https://github.com/jer-k/oil/issues/6) | Enforce application authorization and agent permissions on every dispatch | [#5](https://github.com/jer-k/oil/issues/5) |
| [#7](https://github.com/jer-k/oil/issues/7) | Evaluate a local Code Mode executor with one isolated calendar program | [#6](https://github.com/jer-k/oil/issues/6) |
| [#8](https://github.com/jer-k/oil/issues/8) | Reach a local MCP server through the same tool dispatcher | [#7](https://github.com/jer-k/oil/issues/7) |

## [03 · Recovery on a laptop](https://github.com/jer-k/oil/milestone/3)

Reopen SQLite after process loss. Demonstrate what Oil can recover, what it must report as uncertain and how a retry wakes once with its budget intact.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#9](https://github.com/jer-k/oil/issues/9) | Rebuild a partially completed run from local SQLite | [#4](https://github.com/jer-k/oil/issues/4) |
| [#10](https://github.com/jer-k/oil/issues/10) | Reproduce the lost grocery receipt and document retry safety | [#5](https://github.com/jer-k/oil/issues/5), [#9](https://github.com/jer-k/oil/issues/9) |
| [#11](https://github.com/jer-k/oil/issues/11) | Route one thread to one active loop in the local host | [#9](https://github.com/jer-k/oil/issues/9) |
| [#12](https://github.com/jer-k/oil/issues/12) | Enforce per-run budgets across attempts and restarts | [#9](https://github.com/jer-k/oil/issues/9) |
| [#13](https://github.com/jer-k/oil/issues/13) | Retry eligible operations without repeating unsafe writes | [#10](https://github.com/jer-k/oil/issues/10), [#12](https://github.com/jer-k/oil/issues/12) |
| [#14](https://github.com/jer-k/oil/issues/14) | Wake a saved retry after the laptop sleeps or the host crashes | [#11](https://github.com/jer-k/oil/issues/11), [#13](https://github.com/jer-k/oil/issues/13) |

## [04 · Control a running agent](https://github.com/jer-k/oil/milestone/4)

Handle new messages, pauses, cancellation, approval, upgrades and reconnects within one thread. Demonstrate safe resumption and a visible reason when work cannot continue.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#15](https://github.com/jer-k/oil/issues/15) | Keep steering and queued follow-ups distinct within a single thread | [#11](https://github.com/jer-k/oil/issues/11) |
| [#16](https://github.com/jer-k/oil/issues/16) | Honor cancellation across a restart and account for late results | [#14](https://github.com/jer-k/oil/issues/14), [#15](https://github.com/jer-k/oil/issues/15) |
| [#17](https://github.com/jer-k/oil/issues/17) | Resume a pending grocery approval against the exact proposal | [#6](https://github.com/jer-k/oil/issues/6), [#14](https://github.com/jer-k/oil/issues/14), [#16](https://github.com/jer-k/oil/issues/16) |
| [#18](https://github.com/jer-k/oil/issues/18) | Recover a Code Mode program without repeating completed calls | [#7](https://github.com/jer-k/oil/issues/7), [#10](https://github.com/jer-k/oil/issues/10), [#17](https://github.com/jer-k/oil/issues/17) |
| [#19](https://github.com/jer-k/oil/issues/19) | Upgrade in place and unblock compatible pending work | [#17](https://github.com/jer-k/oil/issues/17), [#18](https://github.com/jer-k/oil/issues/18) |
| [#20](https://github.com/jer-k/oil/issues/20) | Observe committed events and reconnect Watch without changing execution | [#9](https://github.com/jer-k/oil/issues/9), [#15](https://github.com/jer-k/oil/issues/15), [#17](https://github.com/jer-k/oil/issues/17) |

## [05 · Repeatable evals and recordings](https://github.com/jer-k/oil/milestone/5)

Use public agent interfaces to isolate trials, inject observable faults and export a retained run. Distinguish recovery, replay and independent trials.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#21](https://github.com/jer-k/oil/issues/21) | Run an isolated Blood eval through the public agent interface | [#4](https://github.com/jer-k/oil/issues/4), [#6](https://github.com/jer-k/oil/issues/6), [#9](https://github.com/jer-k/oil/issues/9) |
| [#22](https://github.com/jer-k/oil/issues/22) | Inject faults at each dependency and prove they fired | [#8](https://github.com/jer-k/oil/issues/8), [#13](https://github.com/jer-k/oil/issues/13), [#21](https://github.com/jer-k/oil/issues/21) |
| [#23](https://github.com/jer-k/oil/issues/23) | Prove one safe retry across an actual process restart | [#14](https://github.com/jer-k/oil/issues/14), [#18](https://github.com/jer-k/oil/issues/18), [#22](https://github.com/jer-k/oil/issues/22) |
| [#24](https://github.com/jer-k/oil/issues/24) | Test independent exporters with an offline destination | [#9](https://github.com/jer-k/oil/issues/9), [#20](https://github.com/jer-k/oil/issues/20) |
| [#25](https://github.com/jer-k/oil/issues/25) | Export a retained run and load it without the original database | [#21](https://github.com/jer-k/oil/issues/21), [#24](https://github.com/jer-k/oil/issues/24) |
| [#26](https://github.com/jer-k/oil/issues/26) | Distinguish replay, continuation and fresh model trials | [#23](https://github.com/jer-k/oil/issues/23), [#25](https://github.com/jer-k/oil/issues/25) |

## [06 · Live inference and tracing](https://github.com/jer-k/oil/milestone/6)

Keep OpenAI replaceable. Explore personal ChatGPT plan access locally, compare it with the scripted path and inspect a trace across a restart. Keep offline development independent of account access.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#27](https://github.com/jer-k/oil/issues/27) | Adapt OpenAI one response at a time behind the model interface | [#4](https://github.com/jer-k/oil/issues/4), [#7](https://github.com/jer-k/oil/issues/7) |
| [#28](https://github.com/jer-k/oil/issues/28) | Verify local ChatGPT plan access without API-key fallback | [#27](https://github.com/jer-k/oil/issues/27) |
| [#29](https://github.com/jer-k/oil/issues/29) | Exercise the live soccer lookup through local Code Mode and MCP | [#8](https://github.com/jer-k/oil/issues/8), [#21](https://github.com/jer-k/oil/issues/21), [#28](https://github.com/jer-k/oil/issues/28) |
| [#30](https://github.com/jer-k/oil/issues/30) | Trace a run across retries and durable waits with OpenTelemetry | [#20](https://github.com/jer-k/oil/issues/20), [#23](https://github.com/jer-k/oil/issues/23), [#27](https://github.com/jer-k/oil/issues/27) |

## [07 · Context and memory experiments](https://github.com/jer-k/oil/milestone/7)

Use the working loop and evals to investigate visibility, context limits, compaction and optional long-term memory. Choose policies from measurements.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#31](https://github.com/jer-k/oil/issues/31) | Inspect and filter the context for each model request | [#6](https://github.com/jer-k/oil/issues/6), [#21](https://github.com/jer-k/oil/issues/21) |
| [#32](https://github.com/jer-k/oil/issues/32) | Fit large tool results into the model window | [#31](https://github.com/jer-k/oil/issues/31) |
| [#33](https://github.com/jer-k/oil/issues/33) | Compare compaction strategies and recover the exact context after restart | [#25](https://github.com/jer-k/oil/issues/25), [#31](https://github.com/jer-k/oil/issues/31), [#32](https://github.com/jer-k/oil/issues/32) |
| [#34](https://github.com/jer-k/oil/issues/34) | Explore optional long-term memory with a household preference | [#31](https://github.com/jer-k/oil/issues/31), [#33](https://github.com/jer-k/oil/issues/33) |

## [08 · A long-lived Fridgedoor agent](https://github.com/jer-k/oil/milestone/8)

Exercise one household thread with interruptions, weekly work and approvals. Demonstrate the complete scenario locally with synthetic data and keep household rules outside Oil.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#35](https://github.com/jer-k/oil/issues/35) | Test a chore interruption while groceries await approval | [#15](https://github.com/jer-k/oil/issues/15), [#16](https://github.com/jer-k/oil/issues/16), [#17](https://github.com/jer-k/oil/issues/17), [#20](https://github.com/jer-k/oil/issues/20) |
| [#36](https://github.com/jer-k/oil/issues/36) | Start weekly dinner runs from a standing instruction | [#14](https://github.com/jer-k/oil/issues/14), [#17](https://github.com/jer-k/oil/issues/17), [#19](https://github.com/jer-k/oil/issues/19), [#35](https://github.com/jer-k/oil/issues/35) |
| [#37](https://github.com/jer-k/oil/issues/37) | Demonstrate a complete Fridgedoor week against a synthetic household | [#8](https://github.com/jer-k/oil/issues/8), [#23](https://github.com/jer-k/oil/issues/23), [#31](https://github.com/jer-k/oil/issues/31), [#35](https://github.com/jer-k/oil/issues/35), [#36](https://github.com/jer-k/oil/issues/36) |

## [09 · Follow-up research and operations](https://github.com/jer-k/oil/milestone/9)

Investigate automation reuse, data lifecycle and a possible Cloudflare host independently. Record feasibility and tradeoffs before committing to new features or deployment.

| Issue | Experiment | Builds on |
| --- | --- | --- |
| [#38](https://github.com/jer-k/oil/issues/38) | Investigate when a successful Code Mode program can become an automation | [#18](https://github.com/jer-k/oil/issues/18), [#26](https://github.com/jer-k/oil/issues/26), [#36](https://github.com/jer-k/oil/issues/36) |
| [#39](https://github.com/jer-k/oil/issues/39) | Check retention, inspection and restore against an uncertain write | [#10](https://github.com/jer-k/oil/issues/10), [#19](https://github.com/jer-k/oil/issues/19), [#25](https://github.com/jer-k/oil/issues/25) |
| [#40](https://github.com/jer-k/oil/issues/40) | Assess a Cloudflare Durable Object host against the local baseline | [#11](https://github.com/jer-k/oil/issues/11), [#14](https://github.com/jer-k/oil/issues/14), [#18](https://github.com/jer-k/oil/issues/18) |
