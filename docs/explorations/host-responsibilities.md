# Who wakes the agent?

Exploration on 2027-01-01 · [Q41](../questions.md#building-the-first-model-and-tool-loop) · [Q95](../questions.md#suspension-and-resumption) · [D34](../decisions/local-host.md) settles local hosting first. The API remains open.

The host is the application or platform that runs Oil. We already agreed that it provides [one live instance per agent](../decisions/agent-concurrency.md) and [arranges wakeups](../decisions/suspension-and-resumption.md). How much should it know about the work inside a run?

## The missing timer

At 6:00 pm Oil commits a calendar retry due at 6:10. The process dies before it registers the timer. The history is complete. What will cause anyone to read it?

- A local Blood application could ask Oil for pending work on startup and rebuild timers. If the application restarts at 6:12, Oil sees an overdue retry. Nothing runs while the application is offline.
- A Durable Object host could arm a fallback alarm before starting work, then adjust it when Oil reports the next deadline. An early alarm gives the agent another opportunity to check the saved wait, even if no user returns.

Either way, a wakeup asks the actor to check its history. If the retry was cancelled, already started or completed, the alarm alone cannot start it again. [Script recovery](../decisions/executor-recovery.md) stays behind that check.

## Proposed split

Let the host route incoming messages and signals, supply dependencies, and ensure the agent gets another chance to run. Oil could report whether work is active and the earliest deadline, if any. An approval with no deadline can wait for an incoming signal.

Let Oil decide what is due and invoke the injected model and Code Mode services. A host that receives individual commands to execute would have more control over where work runs, but each host would need to coordinate dispatch and report outcomes. Compare the two only if a host needs that control.

## What we explored

Source review on 2027-01-01. Neither host has been implemented.

- [Pi Durable’s example](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L164-L209) arms a fallback before work and exposes active work and the earliest deadline. [Cloudflare’s Pi harness](https://developers.cloudflare.com/agents/harnesses/pi/) uses one lifecycle job per object to keep a recovery alarm while work is active and wake sleeping work when due.
- [Blood’s clock and task guide](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/concurrency.md#L3-L8) describes virtual time for tests. The [Blood loop comparison](../decisions/agent-loop.md#blood-implementations-worth-reading) shows examples of calling services and returning actions to a host.

A later eval could interrupt Oil between saving the deadline and registering the timer. Reopen before and after 6:10, then deliver the same wakeup twice. Count actual attempts and repeat with cancellation.
