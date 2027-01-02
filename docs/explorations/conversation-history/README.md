# Seven compactions in Oil’s design conversation

[Read the full transcript](transcript.md) · [Inspect the boundaries](compactions.json) · [Follow the timeline](timeline.jsonl) · [See model usage](usage.csv)

The most useful examples for [recoverable compaction](https://github.com/jer-k/oil/issues/33) are [C5](transcript.md#compaction-5) and [C6](transcript.md#compaction-6). In each case the application had already accepted Jeremy’s next message when the compaction was recorded. The replacement history stopped at the preceding exchange. The new message joined the provider history immediately afterward.

That distinction matters when Oil restarts. If we use the time a summary finished to decide which inputs it covered, we could skip a correction that the summary never saw. A restart test should check both the last input the compactor used and the point where the replacement took effect.

## Reading the history

The snapshot starts with the Blood MCP question on December 30, 2026 and stops at the request to create this archive on January 2, 2027 at 03:24:46 UTC (January 1 in California). It includes 114 user messages, 139 assistant updates and 110 final answers. The last request is the cutoff, so it has no answer in this snapshot. T3 grouped the messages into 113 runs. [Run 47](transcript.md#run-47) includes a second user message steering the active run.

| Start | What to follow |
| --- | --- |
| [Run 1](transcript.md#run-1) | Blood, MCP, deterministic evals, replay and the problem with seeding a fresh trial from a stronger model |
| [Run 14](transcript.md#run-14) | Agents, Cloudflare, Fridgedoor, the name Oil and the learning goal |
| [Run 24](transcript.md#run-24) | Composition, starting from the loop, the provider, storage and permissions |
| [Run 39](transcript.md#run-39) | Context, observational events, steering, cancellation and execution limits |
| [Run 56](transcript.md#run-56) | Evals, fault injection, tracing, durable steps and how to export runs |
| [Run 76](transcript.md#run-76) | Event recovery, compaction, Threads, external effects and retry identity |
| [Run 88](transcript.md#run-88) | Single ownership, Code Mode, automations, hosts and upgrades |
| [Run 99](transcript.md#run-99) | [Architecture figure](architecture.html), remaining design work and native Blood composition |
| [Run 104](transcript.md#run-104) | GitHub issues, revisions to the plan and the [ticket map](ticket-map.html) |
| [Run 112](transcript.md#run-112) | Inspecting the conversation itself and requesting this snapshot |

These are historical messages. The [decision log](../../decisions.md) and [roadmap](../../roadmap.md) track the project’s current direction. The transcript preserves abandoned proposals and corrections together. For example, compare the recording flag proposed in [run 70](transcript.md#run-70) with the exporter decision in [run 73](transcript.md#run-73).

## What changed at each boundary

Times are UTC from Codex. The input columns are the nearest model usage records on either side, including cached input. They measure two different requests. Tool results and other context can also change between those requests. The counts alone cannot establish a trigger threshold or the size of a summary.

| Point | UTC | T3 item | Discussion | Input before | Input after | User messages matched | Assistant messages matched | Tool pairs |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| [C1](transcript.md#compaction-1) | Dec 31 02:07:59 | 24.18 | Cloudflare capabilities | 185,342 | 30,109 | 24 | 0 | 7 |
| [C2](transcript.md#compaction-2) | Dec 31 03:45:31 | 39.10 | Permissions and context | 179,860 | 26,624 | 39 | 0 | 3 |
| [C3](transcript.md#compaction-3) | Dec 31 05:40:33 | 56.12 | Eval injection points | 186,214 | 30,071 | 57 | 1 | 5 |
| [C4](transcript.md#compaction-4) | Dec 31 18:57:42 | 70.10 | Recovery and recordings | 189,177 | 30,772 | 71 | 1 | 4 |
| [C5](transcript.md#compaction-5) | Jan 1 17:47:41 | 85.2 | Tool definitions | 186,632 | 24,450 | 85 | 1 | 1 |
| [C6](transcript.md#compaction-6) | Jan 1 18:51:34 | 96.2 | Tool ordering | 187,130 | 25,933 | 96 | 1 | 2 |
| [C7](transcript.md#compaction-7) | Jan 1 23:42:08 | 110.10 | Moving storage into the loop | 183,336 | 28,665 | 111 | 1 | 3 |

At every boundary, all visible user messages already logged by Codex appeared verbatim in its replacement history. Only zero or one visible assistant message appeared verbatim. Other material could be represented in the opaque compaction payload. We cannot determine what it says or whether it preserved a particular decision.

Codex also stored a separate collection called `retained_context`. At C7 it had 78 assistant slots, six with empty text, and flagged the assistant collection as incomplete. Only one assistant message matched directly in `replacement_history`, the progress update at `110.8`. Counting retained slots as messages sent to the model would give a misleading result.

## Two orders for one message

At C5, Jeremy said the tool definition should be authoritative. Here is where the message appears in each record.

| UTC on January 1 | Record | Observation |
| --- | --- | --- |
| 17:47:41.254 | T3 item 85.1 | T3 accepts Jeremy’s message. |
| 17:47:41.490 | T3 item 85.2 and Codex line 4072 | The latest visible message in the replacement history is the answer at 84.5. |
| 17:47:41.676 | Codex line 4078 | The text of 85.1 enters the provider log. |

At C6 the same pattern repeats. T3 received `96.1` at 18:51:34.593. Codex recorded the compaction at 18:51:34.874 on line 4637 and the question about ordering at 18:51:35.098 on line 4643. The provider log establishes relative order. Neither trace establishes when the compactor started reading or whether the host was deliberately queuing input.

## Experiments for Oil

Use [D24](../../decisions/run-history.md#compaction-in-the-event-history), [D25](../../decisions/event-recovery.md) and [Q71–Q72](../../questions.md#recovering-and-continuing) as the starting point. These are proposed tests. This archive contains observations of T3 and Codex.

1. **An input arrives during compaction.** Use C5 and C6. Freeze the source history at 84.5 or 95.6. Accept the next user message, commit a synthetic replacement for the frozen history, then restart before requesting inference. Inspect the faux model request. The replacement should be followed by the pending message exactly once. Compare with an uninterrupted run.
2. **A decision changes after compaction.** Follow the recording proposal at C4 through runs 72 and 73. Compact again and restart. Check that the current plan uses an exporter while the original proposal is still available to a historical eval. A text search for the old flag alone cannot tell which proposal won.
3. **Work is already done when the answer is pending.** At C7, 110.8 reports that the issues were updated. A command completed at 110.9 before the final reply. Give a synthetic tool a committed result and interrupt the run at the same point. Recovery should produce the answer without dispatching the tool twice. A transcript alone cannot prove which external writes succeeded.

For these tests, substitute a known replacement value and a scripted provider. Assert the exact sequence of message IDs and tool receipts before and after restart. The encrypted provider payload cannot serve as a reference summary. Keep the choice of summarizer separate from the ordering test.

## What we explored

Local inspection on January 1, 2027 in California. Repository baseline [cd7e077](https://github.com/jer-k/oil/commit/cd7e077). The existing [loop experiment](../inner-loop.md) gives us an in-memory store and injectable dependencies. The [context research](../context.md) identifies the other runtimes to examine before choosing a compaction policy.

- **T3.** Read the current thread’s messages and activity from the local SQLite projection in read-only mode. Order by turn item ordinal through the archive request. Preserve the run and item suffix as a string, so `39.10` and `39.1` remain distinct. T3 run numbers here describe host activity and carry no assumptions about Oil’s run boundaries.
- **Codex.** Read the associated session log in file order. Match visible texts before redaction. All 363 texts were unique here and matched one provider message apiece. Join seven completed compactions in order by time, with at most one millisecond between the two clocks. Use stable IDs in Oil because repeated prompts can have identical text.
- **Replacement history.** Compare visible messages by exact text and pair tool calls with outputs by call ID within each replacement. The counts exclude unmatched text from the visible-message columns. A pair in a replacement says nothing about whether the corresponding effect can safely run again.

### Working with the snapshot offline

| File | Contents |
| --- | --- |
| [Transcript](transcript.md) | Full visible message text in T3 order with inline boundary markers, two question prompts, interruptions and links to the two figures |
| [Timeline](timeline.jsonl) | 1,321 activity records, one JSON object per line. Includes message text, phase, timestamps, status, provider log positions, tool categories and command exit codes. |
| [Compactions](compactions.json) | Seven boundaries with adjacent messages, usage references, visible message IDs in replacement order and separate retained-message lists. A null assistant slot denotes empty text. |
| [Usage](usage.csv) | 707 provider usage records in session order. The line column refers to the original one-based Codex log line. Cached input is included in input. |

Read the timeline in file order. Index records by string ID. For each compaction, resolve its item, preceding message and following message. Resolve the replacement IDs in their listed order. Compare them with visible user messages whose Codex line precedes the boundary. Every such user message should occur once. The only messages earlier in T3 order and later in Codex order at these cuts should be `85.1` and `96.1`. Use the usage line references for the table above. These checks need no credentials or original session files.

### Scope and privacy

Keep this archive local pending publication review. It contains personal conversation and project references. Home directories and private identifiers were normalized. The readable transcript also resolves Oil links against this checkout, labels other local references and trims trailing whitespace. The figures have standalone typography and colors. The structured message text retains the historical link paths after normalization.

The export excludes raw commands and tool payloads, private runtime instructions, internal reasoning, encrypted content and unrelated sessions. It preserves the two displayed figures and question options. It cannot reconstruct the complete provider request, replay live services or show the words of any encrypted summary.
