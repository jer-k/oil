# Transactional outbox

**Deferred research** · [D08](../decisions/storage.md) · [Q47–Q48](../questions.md#storage)

When Jeremy picks this back up, start with a calendar lookup. Oil saves the result in SQLite, then the process dies before the PostgreSQL exporter hears about it. How would the exporter know it missed anything?

An outbox is a list of pending deliveries in the primary store. Oil could save the calendar result and a small analytics event in one SQLite transaction. Both survive the commit together. An exporter could then send the event to PostgreSQL and mark it delivered in SQLite.

Now move the crash one step later. PostgreSQL has accepted the event, but SQLite still says it's pending. Walk through how retrying the export could count the lookup twice and how a stable event ID could prevent that. The retry should never run the calendar tool again.

## What we explored

On 2026-12-30 we identified the [transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) as a candidate. Blood provides [local SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97). Oil would still need a way to track each exporter's progress.

Before choosing a design, compare a dedicated outbox with letting each exporter remember its position in an existing history of committed events. What happens if that history is trimmed while one exporter is offline? No delivery mechanism has been selected or tested.
