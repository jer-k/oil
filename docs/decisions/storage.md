# D08 · Use one replaceable primary store and an array of exporters

**Agreed direction on 2026-12-30** · [Architecture](../architecture.md) · [Storage questions](../questions.md#storage)

Storage holds conversation history and execution state. An application can replace the implementation without changing the agent loop. Each application configures exactly one primary store and an array of zero or more exporters. [D34](local-host.md) selects SQLite for the first local host. [D36](built-in-durability.md) allows an in-memory primary store when history can expire with the process. Fridgedoor could also export data to PostgreSQL for analysis.

## Long-term memory

Long-term memory is a separate, optional agent capability. Oil needs to remember that a calendar lookup returned 6 pm so it can finish this turn. Choosing to remember that the family prefers early dinners from one week to the next is a separate decision. Both kinds of data could share a database. See [Q25–Q26](../questions.md#living-with-a-household-over-time).

## Primary store and exporters

The primary owns reads, commits and recovery. Exporters send selected data to other destinations. With an empty array, all storage stays in the primary. This configuration is illustrative.

```text
storage = {
  primary: SQLite,
  exporters: [
    Postgres(fields = [event_id, tool_name, duration_ms, outcome])
  ]
}
```

In this example Oil reads and resumes from SQLite. PostgreSQL can answer “How often does the calendar lookup time out?” without receiving the family's schedule. Adding an analytics destination shouldn't require it to support resuming an agent.

## Delivery remains open

We'd like the agent to continue while PostgreSQL is offline and let each exporter catch up independently. The [transactional outbox research note](../explorations/transactional-outbox.md) describes one way to do this and a crash scenario to work through with Jeremy later.

An alternative is to require every destination to acknowledge each write before the loop proceeds. That makes an analytics outage block the agent and still leaves a partial write if only SQLite succeeds. Revisit that tradeoff if a second store must support failover or a caller needs confirmed delivery before continuing.

## What we explored

Source review on 2026-12-30. SQLite was selected later in [D34](local-host.md). No backend has been tested and exporter delivery remains open.

- [The storage exploration](../explorations/storage.md) follows a calendar lookup across a restart. Pi Durable's shared storage tests give us a model for checking that different primary stores resume the same work.
- [Blood's SQL layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L34-L53) provide SQLite and PostgreSQL adapters. Picking a layer for a query and coordinating delivery to two databases are separate problems.
- The [transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) records an event alongside the change that produced it. A [local transaction](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) could make both durable together. If Oil already keeps an ordered history, we could instead track each exporter's position in that history.
- [PostgreSQL's INSERT documentation](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT) shows how a unique event ID and `ON CONFLICT DO NOTHING` could prevent a repeated delivery from inflating a count.
