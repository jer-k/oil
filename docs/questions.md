# Open questions

We're working [from the bottom up](decisions.md#d05--work-from-the-bottom-up), starting with [the agent loop](#building-the-first-model-and-tool-loop). Keep IDs stable and link answered questions to the [decision log](decisions.md) or an experiment that settled them.

## Before the first experiment

The [implementation roadmap](roadmap.md) groups these questions into GitHub issues. The first milestone proposes a local workspace, an in-memory store, a direct answer and one scripted lookup. Confirm the scope of one experiment at a time. Later questions can wait until working code helps distinguish the alternatives.

**Suggested starting point.** Can the [agent loop](decisions/agent-loop.md#what-remains-open) complete a conversation offline with an [in-memory primary store](decisions/built-in-durability.md), a [faux model](decisions/faux-model.md) and a test double for the [Code Mode executor](decisions/code-mode-executor.md)?

- A direct answer ends the run after one model call. The executor never runs.
- For a soccer lookup, the faux model submits a program. The executor double returns a fixture for that program. The second model request contains the original Code Mode call and exactly one matching result. The model answers and the loop stops.

For each model call, have the faux model check that its request intent is already committed when it receives the request. Verify the recorded outcome afterward. This checks how Oil advances the conversation and orders its writes. It leaves actual script execution and crash recovery untested. The [lost receipt](explorations/lost-receipt.md) follows in [issue #10](https://github.com/jer-k/oil/issues/10) once we can observe both local history and external effects.

For the loop experiment, try calling injected Blood services directly ([Q41](#building-the-first-model-and-tool-loop)). Revisit that choice when testing where to persist progress. Choose the toolchain during setup and let the test inform the first interfaces. Use [native Blood dependency injection](decisions/agent-composition.md) to assemble the test.

## Durable execution decisions

[D25](decisions/event-recovery.md) settles how to rebuild state. [D26](decisions/durable-facts.md) settles which facts to preserve. [D29](decisions/tool-call-identity.md) settles retry identity. [D30](decisions/agent-concurrency.md) settles ownership. [D31](decisions/code-mode.md) settles the tool path. [D32](decisions/code-mode-executor.md) makes the executor replaceable. [D33](decisions/executor-recovery.md) settles recovery guarantees. [D34](decisions/local-host.md) selects a replaceable local host with SQLite. [D35](decisions/upgrades.md) settles upgrades and automatic resumption of compatible work. [D36](decisions/built-in-durability.md) puts recording in every loop.

Revisit [the lost receipt](explorations/lost-receipt.md) for who can resolve an unknown outcome under Q01–Q04. Use the [upgrade trials](explorations/upgrades.md#a-check-for-later) to test resumption across deployments. Leave event names, transaction details and locking mechanisms for implementation. [Exporter delivery](#storage) can be discussed independently.

## Storage

[D08](decisions/storage.md) settles the roles in Q47. One primary store owns recovery. An array of exporters receives selected data. Long-term memory is a separate capability.

- **Q112.** Can we export a run later if the exporter was absent? **Yes, for retained runs under [D24](decisions/run-history.md).** See Q107 for field selection and the [file-only calendar test](explorations/run-recordings.md#a-first-check-for-later).
- **Q47.** Which delivery guarantees should [independent exporter consumers](explorations/storage.md#exporters-as-independent-consumers) offer? Can the run finish locally while PostgreSQL is offline? Must every event eventually arrive? Revisit the [transactional outbox](explorations/transactional-outbox.md) with Jeremy later.
- **Q48.** Which fields may each destination receive? How do we replay missed events without double-counting them or exporting private conversation content? See the [SQLite and PostgreSQL example](decisions/storage.md#primary-store-and-exporters).
- **Q44.** Do we need a separate run checkpoint? **Resolved in [D25](decisions/event-recovery.md).** Start with committed events, including waits and attempts that may never appear in messages.
- **Q45.** Should the loop use a Blood service that loads and commits Oil records, or depend directly on `sql.Db`? Which tests would prove that swapping stores preserves recovery behavior?
- **Q46.** Which changes must become visible together after a crash? What can an in-memory test establish, and what requires reopening a file after killing the process? See [the storage exploration](explorations/storage.md) and Q11.

For Q45 and Q46, one Oil service demonstrated in-memory commits, reconstruction and loss of history when discarded. Persistent storage and commit behavior after a crash still need a separate experiment. [Model step experiment](explorations/model-step.md)

## What can Oil promise?

- **Q01.** When Oil can't tell if an external write succeeded, what should it promise the caller? When is it acceptable to stop and say “I don't know”?
- **Q02.** What [guarantees must a tool offer](explorations/tool-effects.md) for automatic recovery to be safe? Can it accept a stable request ID, look up a receipt, or prove what changed? How long is that evidence valid?
- **Q03.** [D29](decisions/tool-call-identity.md) uses the saved step to distinguish retries from fresh calls. [D31](decisions/code-mode.md) requires distinct nested call identities within a script.
- **Q04.** What must survive [before dispatch, after success and after an ambiguous response](explorations/durable-events.md#one-grocery-write)? [D26](decisions/durable-facts.md) settles intent and outcome recording. Which facts require evidence from the remote service?
- **Q05.** What does the first [lost receipt experiment](explorations/lost-receipt.md) need to demonstrate? What result would change our minds?

## Composing an agent

- **Q40.** Should the model loop be an optional capability? **Resolved in [D06](decisions/agent-loop.md).** The agent loop is Oil’s base primitive.

- **Q37.** [D36](decisions/built-in-durability.md) makes execution recording intrinsic to the loop. Which remaining behaviors among the [six behaviors](project.md#agent-lifetimes) should an application be able to leave out independently? Can the same planner wait for approval with or without recurring schedules? See the [Cloudflare and Blood research](explorations/composable-agents.md).
- **Q38.** [D37](decisions/agent-composition.md) starts with Blood services and layers. Which future features share enough startup or wakeup logic to warrant a common lifecycle? Which choices can each household change while the agent runs?
- **Q39.** [D35](decisions/upgrades.md) keeps pending work blocked when a capability disappears and resumes eligible work automatically when it returns. How do we establish compatibility after a tool is renamed or replaced?

## Before choosing an execution model

[D22](decisions/execution-vocabulary.md) defines conversation, run, turn and step. Use [one partially completed turn](explorations/durable-execution.md) to explore recovery.

- **Q104.** How can we verify [D25](decisions/event-recovery.md) preserves each completed step in an unfinished turn? Try the [interrupted lookup](explorations/durable-execution.md#a-check-for-later).

- **Q105.** Which [OpenTelemetry GenAI spans](explorations/genai-tracing.md) represent Oil’s steps? How do we distinguish a tool request, execution, retry and reused result without double-counting calls?
- **Q106.** How should we [correlate work across a durable wait or crash](explorations/genai-tracing.md#what-changes-after-a-crash)? Which identifiers belong to Oil, and when should a resumed span use a parent or a link?

- **Q06.** [D04](decisions/agent-lifetimes.md) pairs one agent with one thread for both lifetimes. Do they need separate IDs? How do we identify runs and steps within the thread? What happens to pending work if the thread is archived?
- **Q07.** Where can a run pause, fail, retry, be cancelled or require a person? How does the caller learn which happened?
- **Q08.** Which [recovery approach](explorations/recovery-strategies.md) should Oil use? **Resolved in [D25](decisions/event-recovery.md).** Rebuild the conversation and run state from committed events. Q01 remains open for uncertain writes.
- **Q09.** Can a Blood wrapping layer supply enough information to recover a step? Where do we need explicit step identities or control flow?
- **Q10.** [D30](decisions/agent-concurrency.md) assigns exclusive access to the host. Repeated wakeups recheck pending work. How should Oil handle a late result from an earlier attempt?
- **Q11.** [Which local changes must commit together](explorations/recovery-strategies.md#what-should-we-save-first)? Which clock readings, generated IDs, model responses and configuration values must remain stable across recovery?
- **Q12.** [D35](decisions/upgrades.md) chooses in-place upgrades and versioned durable data. How do we read or migrate older formats, detect incompatible changes and inspect or repair a blocked run? See [an approval across deployments](explorations/upgrades.md#an-approval-spans-a-deployment).

## Tool permissions

- **Q56.** One combined policy or two layers? **Resolved in [D10](decisions/permissions.md).** Check application authorization and agent permissions separately before dispatch, including on resume.

- **Q53.** Are [read only, ask before changes and full access](explorations/permissions.md) presets for an application-supplied policy? Can a thread narrow an agent's default permissions? Who can widen them?
- **Q54.** How does an application classify what a specific tool call can do, especially when its arguments determine whether it writes? What happens when the effect is unknown?
- **Q55.** Does approval cover one exact call, a session or a standing instruction? How should a scheduled run wait, expire or resume when permissions change? See Q20–Q23.

## Building the first model and tool loop

- **Q99.** [D31](decisions/code-mode.md) makes Code Mode the only path to tools. How should a script’s nested calls appear in recovery history and evals?
- **Q116.** Under [D32](decisions/code-mode-executor.md), how does an executor tell the model which language and tool bindings it supports? [D33](decisions/executor-recovery.md) requires safe continuation or an explicit interruption. At implementation time, compare [replay and snapshots](explorations/code-mode.md#resuming-a-script-after-approval) for the same approval. How does an executor detect an incompatible version?
- **Q49.** [D09](decisions/tools.md) lets outer layers supply native Blood functions, MCP tools and scripted fixtures. How should callers pass them to the loop? What common definition, result format and access checks do they need?
- **Q41.** Should the loop call model and tool services directly or return the next action for the host to execute? Compare the [Blood examples](decisions/agent-loop.md#blood-implementations-worth-reading) on the same scripted conversation.
- **Q43.** [D07](decisions/model-provider.md) chooses OpenAI first. Can a local Oil client complete a tool round trip with ChatGPT plan permission alone? Which Blood client components meet the current request and authentication requirements?
- **Q42.** Which parts of [a Blood model client](decisions/agent-loop.md#what-blood-provides) can we reuse while keeping control of tool execution and conversation history?
- **Q13.** The [workspace experiment](explorations/blood-workspace.md) verifies Blood 0.0.30 and the offline build setup on Jeremy’s laptop. Which primitives should we learn directly, and where is an existing package sufficient?
- **Q14.** What interface can serve both a scripted model and a live provider? How should it represent tool calls, partial streams, usage, provider errors and cancellation?
- **Q16.** [D30](decisions/agent-concurrency.md) permits independent tools to run in parallel. [D33](decisions/executor-recovery.md#parallel-calls-on-restart) covers preserving what a script already observed. At implementation time, how do we identify independent calls, handle conflicting writes and test resumption when the second lookup finishes first?
- **Q17.** Should the first MCP experiment use a small Blood server, the existing Fridgedoor HTTP server, or both for comparison? Which contract should they share?
- **Q18.** How does the model discover relevant tools from a large catalog? What changes when skills, descriptions or the set of permitted tools change?
- **Q19.** [D27](decisions/tool-recovery.md) keeps tool internals opaque. [D28](decisions/tool-definitions.md) and [D29](decisions/tool-call-identity.md) settle the source of capabilities and MCP retry eligibility. How would a tool expose receipt lookup? Which layer translates transport failures, stale data and tool errors into recovery decisions?

## Run control

[Pi and Cloudflare comparison](explorations/run-control.md) · See also [Q07–Q12](#before-choosing-an-execution-model) for recovery and [Q16](#building-the-first-model-and-tool-loop) for parallel tools.

- **Q52.** Who chooses how to handle a message while a run is busy? **Resolved in [D13](decisions/message-handling.md).** Oil exposes steering and follow-ups. The application chooses between them.
- **Q82.** When can a correction first affect the current batch of tools? If the run ends before the correction arrives, should Oil return it to the caller or start new work?
- **Q88.** [Deferred scenario](scenarios/pending-grocery-approval.md). While dinner approval is pending, can the same agent answer a new question about chores? Does the first run stay suspended or end with a saved proposal? How would Stop target the intended work?

### Cancellation

[D14](decisions/cancellation.md) settles the principles. Defer the following questions until we can test them against running code.

- **Q83.** Which [cancellation controls](explorations/cancellation.md) should Oil expose? Can a caller stop waiting, withdraw a queued input, cancel a run or clear the thread's queue independently? Which queued inputs survive cancellation or failure?
- **Q84.** When does Oil acknowledge a cancellation? What work can still finish, and how do we report a write whose outcome is unknown? How do we verify that recovery honors an accepted stop after a crash?
- **Q86.** What if a cancellation races with an approval, a retry or a child task? Which must stop together, and can a late approval revive work?
- **Q87.** Should a run's cancellation discard its steering, hold dependent follow-ups or let independent requests proceed? Who decides whether a follow-up depends on the cancelled work?
- **Q89.** Who can cancel work in one household thread? Can a child stop a run started by a parent? Who can stop a scheduled run or disable the standing instruction?
- **Q90.** What should the caller see if Stop arrives twice, after completion or after another run has started? How does Oil identify the intended run when a client reconnects?
- **Q91.** If a tool ignores cancellation, how long should Oil wait? Can the run stop with the tool outcome still unknown? How should a later receipt update the record without restarting the run?

### Execution limits

[D15](decisions/execution-limits.md) settles per-run enforcement, recovery and reporting. Defer the accounting details until implementation.

- **Q15.** How do we count turns, tool calls, tokens, cost and elapsed time? How do we account for usage when a process crashes before the provider reports it? Which defaults or budget extensions should Oil support?
- **Q85.** Does the last allowed model call get to dispatch tools? Do retries, explicit continuations and time waiting for approval count against the same task budget?

### Retry policies

[D16](decisions/retry-policies.md) settles global and per-tool policies, explicit tool opt-in, limits, durability and cancellation. Defer these details until implementation.

- **Q92.** How should adapters classify transient failures when the [tool definition](decisions/tool-definitions.md) permits a retry? How do global and per-tool settings combine? See [Q01–Q05](#what-can-oil-promise) and [Q19](#building-the-first-model-and-tool-loop).
- **Q93.** How do provider, transport and loop retries share the run’s limits? Which attempt counts and backoff rules should we use? How do we restore a pending retry without resetting its budget? See the [calendar and grocery examples](explorations/run-control.md#retry-policies).

### Suspension and resumption

- **Q94.** How can work wait without a live process? **Resolved in [D17](decisions/suspension-and-resumption.md).** Oil persists the wait. The host wakes Oil on a deadline or matching signal. Oil rechecks cancellation, remaining budget and permissions.
- **Q95.** [D34](decisions/local-host.md) requires the local host to rediscover waits on startup or resume. How should it do that after a [crash before timer registration](explorations/host-responsibilities.md#the-missing-timer)? What happens if a signal arrives twice, before the wait is saved or after cancellation? See Q10, Q86 and the deferred [approval scenario](scenarios/pending-grocery-approval.md).

## Events

- **Q81.** Can subscribers control execution? **Resolved in [D11](decisions/events.md).** Subscribers only observe. Events report activity, Storage preserves recovery state and Watch shows the current view.

- **Q51.** Which events must wait for a commit? **Resolved in [D12](decisions/event-durability.md).** Durable events follow a confirmed primary commit. Ephemeral progress can stream immediately and may be lost on restart.

- **Q76.** On reconnect, should a client receive the current conversation and live progress, replay missed events from a saved position, or have both options? How does it handle gaps and duplicates?
- **Q77.** How do we distinguish [a proposed tool call, a denial, dispatch, completion and a saved result](explorations/durable-events.md)? Which IDs link retries and parallel calls to their messages, turns and runs?
- **Q78.** How long, if at all, should the loop wait for a subscriber? When should Oil combine, drop or retry updates? How can an eval detect an incomplete recording without changing the run?
- **Q79.** Who may subscribe to one run or the entire thread? Which details can a phone, shared display, eval or diagnostics exporter see? What happens to a live subscription when access changes?
- **Q80.** Which committed events should also be exposed to subscribers? [D25](decisions/event-recovery.md) requires recovery from the primary store even when nobody subscribes. See Q47–Q48 and Q76.

## Context and compaction

Deferred until implementation. Start with a short conversation and inspect what reaches the second model call. The [context exploration](explorations/context.md#research-to-pick-up-later) links OpenClaw, Pi Durable and the Codex CLI to the questions below. The proposed builder and contributors are still options.

### Assembling a request

- **Q50.** Who assembles the next model input? Should Oil provide a default builder, require an application-supplied Blood service or let the caller replace the default? Where does provider-specific conversion begin?
- **Q59.** Can contributors only add information, or can they filter, redact, reorder and rewrite previous messages? Which parts, if any, are protected from edits?
- **Q60.** In what order do contributors run? If a saved preference conflicts with a new correction, how do we resolve the conflict and remove duplicates?
- **Q61.** What runs once per thread, per user message or before every model call? What can we cache, and what happens if a contributor times out or fails?

### Choosing what the model can see

- **Q62.** Which parts of a long-lived agent’s thread should a scheduled Sunday run see when nobody has sent a new message? When do we retrieve memory instead of including it by default?
- **Q63.** How do we keep trusted instructions distinct from user text, retrieved facts and tool output, even after summarization? Can we trace each claim back to its source?
- **Q64.** Which tool definitions and results belong in the request for this person? Who filters a shared calendar result before it reaches a model, including a model used for summarization? See Q18 and Q25.
- **Q58.** On resume, which facts do we refresh and which must stay fixed? If access changes or a fact is deleted, how do we find and invalidate affected messages, summaries and cached inputs?

### Fitting the model window

- **Q65.** Who estimates tokens for instructions, tools, history and attachments? How much space do we reserve for a reply and the next tool round trip? How do we reconcile estimates with reported usage?
- **Q66.** When a single result or image dominates the window, should we trim it for this call, replace it with a reference or fetch a smaller slice? How can the model recover omitted detail?
- **Q67.** What if the model rejects the request anyway, the newest message alone is too large or we switch to a smaller model? How do we bound retries and handle provider-specific items the new model cannot read?

### Compacting a conversation

- **Q68.** What triggers compaction, and when does it run? Compare a manual request, a token threshold, idle time and an overflow response. Can the conversation continue while it runs?
- **Q57.** Where can we cut history without splitting a tool call from its results? What stays verbatim, and where do we keep the exact proposal, approval and receipt even if their messages leave the window?
- **Q69.** Who produces the summary? Compare deterministic extraction, a separate model call and provider-managed compaction. What format preserves the goal, constraints, decisions, corrections, identifiers and unfinished requests?
- **Q70.** On the second or tenth compaction, should we update a summary or rebuild from source records? How do we detect missing details, recover them and flag a summary we cannot trust?

### Recovering and continuing

- **Q71.** How should [compaction events](decisions/run-history.md#compaction-in-the-event-history) identify the exact entries covered, the summary they supersede and the point at which the new context took effect?
- **Q72.** What if a correction, tool result, competing summary or reset arrives while compaction runs? How do we reject stale work without dropping or duplicating new input?
- **Q73.** What should be identical when we continue, restart or fork the same conversation? Which instructions and live facts should change, and which pending operations belong only to the original run?

### Inspecting and evaluating context

- **Q74.** How can a [scripted model](explorations/eval-dependencies.md#what-the-script-can-check) inspect the assembled input independently of OpenAI? How can a developer see which items were included, omitted or shortened, why and at what cost, without logging private content?
- **Q75.** How do we compare full history, temporary pruning and repeated compaction on the same task? Which checks prove the agent honors a correction, preserves an approval boundary and avoids duplicate work? What do we measure for quality, cost and latency?

## Living with a household over time

- **Q20.** How do we authenticate the person making a request, carry their identity through MCP, and recheck authority on a future scheduled action?
- **Q21.** Which decisions belong to the application, the runtime and the model? Which actions require approval, from whom, and for how long?
- **Q22.** What exactly does a parent approve? When are proposed dinners saved, and what changes invalidate approval of the groceries?
- **Q23.** What happens if an approval arrives twice, after cancellation, or after the next Sunday run has started?
- **Q113.** Deferred. When does a [successful Code Mode program](explorations/automations.md) capture enough of a standing instruction for reuse? Who accepts it and what should evals check?
- **Q114.** Deferred. Can a scheduled occurrence run with zero model turns? How do we represent fresh model judgment between scripts when needed?
- **Q115.** Deferred. How should a saved program be versioned, paused, replaced or retired? What should happen after partial success or a tool change?
- **Q24.** Who owns recurring instructions? How do we handle edits, time zones, daylight saving changes, missed wakeups and overlapping runs?
- **Q25.** Which parts of the household thread can each member or a wall display see? What happens when permissions change mid-run?
- **Q26.** Deferred until implementation. Which facts become [long-term memory](decisions/storage.md#long-term-memory)? Who can inspect, correct or forget them? How do we keep summaries from losing the original evidence for an approval?
- **Q27.** When should the assistant speak up, ask for help, stay quiet or notify someone that a task is incomplete?

## Proving it works

[D18](decisions/dependency-injection.md) settles independent replacement. [D21](decisions/eval-harness.md) defines the four responsibilities of the harness. The API and implementation checks remain open.

- **Q102.** How can a trial [target a fault](decisions/eval-harness.md#one-write-four-places-to-fail) by operation, attempt and timing, then prove it fired? What should the harness report when the agent never reaches that point?
- **Q103.** Can the harness count model requests, tool invocations, HTTP attempts and committed writes separately when retries happen at multiple layers? What evidence must the harness retain outside the agent process?

- **Q101.** Should `oil.eval` depend on `oil.agent` as a separate first-party package? **Resolved in [D20](decisions/eval-package.md).** Yes. Check the cost of using the faux model alone once the runner has dependencies.
- **Q100.** How should a [single Blood scenario](explorations/eval-dependencies.md#one-scenario-two-trials) express its starting state, inputs and expected outcomes for scripted and live trials? Which checks belong to the scenario, and which depend on the trial?
- **Q96.** How will we verify that the tool registration API in Q49 lets us [supply a synthetic service underneath a real tool](explorations/eval-dependencies.md) independently of the model?
- **Q97.** How can real handlers share one isolated household per trial, preserve it across a restart and expose the actual service calls and final state for assertions?

- **Q98.** Can an ordinary Blood test [distinguish a retry from a new turn across a restart](explorations/eval-dependencies.md#one-retry-across-a-restart) using [Oil’s faux model](decisions/faux-model.md) and public runtime operations? What state should the test keep independently of Oil?
- **Q28.** What failures can we reproduce with a fixed clock, scripted model and test layers? Which guarantees require killing a real process and reopening its store?
- **Q29.** Which assertions concern first-attempt correctness, eventual recovery, final application state, unauthorized actions and answer quality? How do we allow different valid paths?
- **Q30.** How do we tell an incomplete simulation from an agent failure when the model makes a request our fixtures didn't anticipate?
- **Q107.** Which records in the primary store can [recovery and evals share](explorations/run-recordings.md)? Which extra inputs should recording capture, and how can we keep credentials and private household data out of a portable fixture?
- **Q108.** How can an application supply a seed or snapshot of the world before the first model call? Which evals remain possible if only the recorded responses are available?
- **Q110.** When is a fresh fixture factory enough, and when should the application provide [capture and fork operations](explorations/run-recordings.md#what-would-a-dependency-need-to-provide) for a group of services that share state?
- **Q111.** Can a trial distinguish [identical lists with different receipts](explorations/run-recordings.md#two-identical-lists-two-different-receipts) after a restart? Which facts must be saved and which can we recreate with fault injection?
- **Q109.** How should recorded calls match across runs when call IDs, order or prior writes differ? Compare [the second grocery read](explorations/run-recordings.md#the-first-place-vcr-breaks-down).
- **Q31.** When are we testing a whole task, a handoff at a checkpoint, or a safeguard against a recorded action? Which context is fair to provide each model?
- **Q32.** How many trials and which baseline do we need to compare reliability, cost and latency? What traces are worth keeping, and how do we keep household data out of them?

## Deployment and maintenance

- **Q33.** [D34](decisions/local-host.md) chooses a local Blood host and SQLite first. What changes would a later Cloudflare host require?
- **Q34.** If we use Durable Objects, what gets an object identity? How do we route wakeups and coordinate work across households, conversations and runs?
- **Q35.** What can stay in Blood on WebAssembly? What host support do model streaming, MCP transport, storage, alarms and concurrency need?
- **Q36.** How do we diagnose failed work, handle retention and deletion, migrate state and restore from backup without repeating external actions?
