# Can Oil reuse what worked last Sunday?

Exploration on 2027-01-01 · [Q24 and Q113–Q115](../questions.md#living-with-a-household-over-time) · Deferred on 2027-01-01. No automation design agreed.

> Every Sunday, check the coming week for soccer nights with unfinished chores. If there are conflicts, send me one reminder listing them.

Jeremy’s idea is to make an automation a first-class part of Oil. The first time it fires, the model works out how to do the job through [Code Mode](../decisions/code-mode.md). After success, Oil saves the program. Later occurrences can run that program with fresh inputs and skip the planning turn.

## What did the first run actually teach us?

Suppose soccer and chores overlap on Tuesday. Two implementations produce the same reminder.

- The model reads the calendar and chores in one script, spots Tuesday itself, then writes a second script to send a Tuesday reminder.
- A single program reads both lists for the supplied week, computes the overlap, and sends one reminder only when the overlap is nonempty.

Both histories show two reads and a send. Only the second program contains the decision about whether to send anything. Saving the sequence of calls loses the condition. Even saving every script in order can lose a decision made by the model between scripts.

The reverse case is just as useful. If the first Sunday had no conflicts, the trace contains no send at all. A reusable program can still include the branch for a future conflict. That branch has never been exercised.

## What carries forward?

A candidate automation could keep the standing instruction, schedule and time zone, who requested it, and a version of the program with explicit inputs. Each occurrence gets its own run and history. A saved version should remain available to an interrupted run even if the user later edits the automation.

| Situation | What Oil could reuse | What must be checked |
| --- | --- | --- |
| The process dies during this Sunday’s reminder | This occurrence’s program, inputs and committed outcomes | Which calls are still pending? A lost reply may leave delivery uncertain. |
| The same Sunday trigger arrives twice | The existing occurrence | Has it started or finished? A duplicate trigger must not send a second reminder. |
| Next Sunday arrives | The program and standing instruction | Bind the new week and read current data. Recheck authority and approval requirements at each call. |
| The user changes the instruction | The old version as a reference | Does the change require a new program? What happens to a pending send? |

This separates [recovery](../decisions/event-recovery.md) from reuse. Never carry a prior delivery receipt, per-run approval or write key into a new week. If a program fails after a write, recover that occurrence before allowing a replacement to repeat any work.

## Where the model still earns its keep

The conflict reminder could run entirely in code after setup. [Planning dinners](../project.md#the-household-assistant) is different. The program can gather current constraints and prepare a review, while choosing appealing meals may still call for a model each week. Ask which decisions the program can express and which need fresh judgment.

A first-class automation could own the trigger, intent, enabled version and run history independently of the conversation’s context window. A saved script alone has no schedule or authority. A schedule alone still leaves the model to plan every run. Keep the trigger above the [agent loop](../decisions/suspension-and-resumption.md#what-belongs-above-the-loop). Whether a run can have zero model turns is open under [D22](../decisions/execution-vocabulary.md).

## One check before automatic reuse

Use the [eval harness](../decisions/eval-harness.md) to try the candidate in isolated synthetic households. Replace the sender with a recording fixture and make an unexpected model call fail the trial. Do not repeat the first live delivery to validate the script.

| Fixture | Expected outcome |
| --- | --- |
| Week one has a Tuesday conflict | One Tuesday reminder |
| Week two moves the conflict to Thursday | One Thursday reminder with current chores |
| Week three has no conflicts | No send |
| Week four has two conflicts | One reminder covering both |
| The requester loses access | No unauthorized read or send |

These checks can expose hard-coded values and missing branches. Passing them cannot establish the user’s intended scope of future actions. How to choose the checks, who accepts the program, and when a failed run should return to the model remain open.

## What we explored

Source review on 2027-01-01. No program was executed or scheduled.

- [Cloudflare snippets](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/docs/codemode/snippets.md#L3-L49) save source from a prior execution, accept new input and leave selection to the application. Oil could bind an accepted version directly to a recurring trigger. [Cloudflare’s runtime docs](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#snippets) warn that saving alone does not establish successful execution.
- [Pi Durable](https://github.com/earendil-works/pi/blob/0c0e2bfd456dc135594e7dc67c9ac3ca90640d58/packages/durable/README.md#L477-L479) replays recorded results to resume one script. Starting next Sunday with those results would silently reuse stale data.
- [BloodJS host functions](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/README.md#L197-L228) illustrate how a Blood layer could run the same source against new fixtures. Oil still needs to decide how to provide trusted inputs, track executions and handle incompatible tools. No engine has been selected.
