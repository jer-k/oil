# What must survive between model calls?

Exploration from 2026-12-30 · [Storage questions](../questions.md#storage) · Source review only. See [D08](../decisions/storage.md) for the agreed scope. The interface and database remain open.

The [agent loop](../decisions/agent-loop.md) asks a [model provider](../decisions/model-provider.md) for the next response. Where does it get the conversation after a restart? One candidate is a separate storage service that the loop can use with any model provider, including a script.

## Follow one calendar lookup

A parent asks what to make before soccer. The model requests a calendar lookup. The calendar says the game starts at 6 pm. The process dies before the model suggests dinner.

| What survived | What Oil can do on restart |
| --- | --- |
| The parent’s question and the model’s tool request | Identify the outstanding call. Repeating a read may return a changed schedule. |
| The question, request and matching result, with the run ready for another model call | Send the saved 6 pm result back to the model without querying the calendar again. |
| The final answer and a completed run | Show the answer without asking the model again. |

Two kinds of information matter here. **Conversation history** tells Oil what the participants said and which tool result belongs to which call. **Execution state** tells Oil whether it owes the parent another step. A preference like “we usually eat before soccer” has a different lifetime and sharing rules. We can leave [long-term memory](../questions.md#living-with-a-household-over-time) for a separate discussion.

## What we explored

[Pi sessions](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/coding-agent/docs/session-format.md) store a tree of entries in JSONL. The [active branch](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/coding-agent/docs/sessions.md) supplies history for the next prompt. Opening a conversation and knowing which work to resume are separate problems.

[Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/types.ts#L947-L962) distinguishes entries, tasks, submissions and other records. Its [storage interface](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/types.ts#L1380-L1397) lets a caller save related changes atomically. Its [shared tests](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/testing/storage-conformance.ts#L140-L214) check what callers observe when a commit fails. That gives us a way to define what it means for two stores to be interchangeable.

[Blood’s SQL package](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L34-L53) lets the same code use `sql.sqlite.Memory` in a test and `sql.sqlite.Open` for a local file. Both use [bsqlite](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/sqlite/README.md). Use a [transaction](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) when changes must succeed together. A [batch alone](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L170-L174) can leave earlier writes in place.

Other options help test the design. [Blood’s key/value store](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/kv/README.md#ownership-and-transactions) could hold a snapshot per run. [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/) expose storage through the host. A future Cloudflare implementation would need a bridge to that API. A local SQLite file alone doesn't establish compatibility.

## A first question to test

Can the loop infer the next step from the last saved entry? A single calendar result might be enough. Now add a second tool call for the pantry. After saving only the calendar result, Oil still owes the model a pantry result.

Compare reconstructing outstanding calls by ID from history with saving a checkpoint alongside the results. A checkpoint makes pending work explicit and creates a second record to keep consistent. If we try it, interrupt the write between the result and the checkpoint. On reopening, we should see both changes or neither. Run the logic in memory first, then kill a process and reopen a file to test recovery. [Power loss is a separate guarantee](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L192-L196).

Either design still faces the [lost grocery receipt](lost-receipt.md). Oil can commit its local records together. If a grocery service accepts a write just before Oil dies, local storage alone cannot establish what happened remotely.

## Exporters as independent consumers

Source review on 2026-12-31. An option for [Q47](../questions.md#storage), still untested.

The loop produces [committed events](../decisions/durable-facts.md). Each continuous exporter could read the primary history from its own saved position. If the file exporter has reached event 42 and PostgreSQL has acknowledged only 37, PostgreSQL can resume at 38 while the file exporter continues. An on-demand export can read one retained run directly.

[Blood’s channels](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/concurrency.md#L39-L49) support bounded queues and nonblocking sends. Receivers on one queue divide the work. To wake every exporter in a local process, try a separate small channel per worker. A wakeup means “check the history.” Workers should also check on startup and periodically so a missed wakeup cannot strand work.

[Blood’s OpenTelemetry exporter](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/pkg/otel/http/README.md#L111-L139) provides a concrete example of batching, draining and shutting down a worker. Oil would still need to handle a crash after the destination accepts a batch but before the exporter saves its position. Leave delivery guarantees open.
