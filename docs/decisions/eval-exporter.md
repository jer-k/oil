# D23 · Configure eval recording through the exporter

**Agreed on 2026-12-31** · [Architecture](../architecture.md) · [Q107](../questions.md#proving-it-works) · [Q112](../questions.md#storage)

An application enables automatic file export by adding the built-in eval exporter to its [storage configuration](storage.md). Model calls and agent runs take no recording flag. The primary store owns commits and recovery. The exporter writes committed run data to a portable file that [oil.eval](eval-package.md) can load without the original database.

For example, Fridgedoor could save Astra’s calendar lookup in SQLite and export the run. A test on another machine could read the file, match the lookup and return the recorded 6 pm result. A new trial writes its own state. The file only covers interactions the exporter captured.

A per-run switch would let callers select individual runs, but every caller would have to know when to request a recording. Keeping that choice in storage configuration lets the same loop run with or without the eval package. If volume or privacy makes recording every run unsuitable, explore filtering at the exporter.

[D24](run-history.md) also allows exporting Tuesday’s retained run on Friday, even if the exporter was absent on Tuesday. Delivery, redaction and file format remain open.

## What we explored

Source review on 2026-12-31. No exporter or loader has been implemented.

- [D12](event-durability.md) describes a crash after a commit and before notification. Oil needs a way for the exporter to read committed records even when a subscriber misses an update.
- [Blood’s SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) can commit related database changes together. Oil still needs to define how an exporter obtains those records and how a loader detects an incomplete file.
- [The proposed calendar test](../explorations/run-recordings.md#a-first-check-for-later) checks portability. Revisit the exported data if a test still needs the original SQLite database to reconstruct the model input or tool result.
