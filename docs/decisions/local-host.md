# D34 · Build and test locally with a replaceable host

**Agreed on 2027-01-01** · [Architecture](../architecture.md) · [Q33–Q35](../questions.md#deployment-and-maintenance) · [Q95](../questions.md#suspension-and-resumption)

Build and test Oil on Jeremy’s laptop. Oil will provide a local Blood host, with SQLite as the initial [primary store](storage.md). Keep hosting replaceable independently of storage, the model and the Code Mode executor. Cloudflare is the likely later deployment target. Local development and tests must work without a Cloudflare account or deployment.

The host routes inputs, supplies dependencies, maintains [one live instance per agent](agent-concurrency.md) and arranges wakeups. Oil owns run history, decides what is due and applies the [resume checks](suspension-and-resumption.md). Keep platform-specific timers and alarms in the host.

If a retry is due at 6:10 and the laptop is asleep, no local process can run it then. When the host resumes or starts again at 6:12, it must be able to rediscover the saved wait and ask Oil to check it. A cancelled or completed retry stays closed.

Starting on Cloudflare would test deployment constraints earlier. A local process makes it easier to stop between writes, inspect SQLite and restart against the same history. Revisit hosted execution when we need wakeups while the laptop is offline or want to test platform compatibility.

## What we explored

Design review on 2027-01-01. No host has been implemented or deployed.

- [Blood’s SQL layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L34-L53) include a SQLite adapter. The [restart scenario](../explorations/host-responsibilities.md#the-missing-timer) tests whether the local host can recover a wait even if it never registered a timer.
- [Pi Durable’s host example](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L164-L209) separates the next deadline from the mechanism that wakes the agent. The precise Blood interface and any future Cloudflare bridge remain open.
