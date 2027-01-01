# A chore question interrupts grocery approval

**Deferred on 2026-12-30** · [Q88](../questions.md#run-control) · No approach chosen or tested.

Fridgedoor has [one long-lived agent and one thread](../decisions/agent-lifetimes.md). The agent has proposed this week's dinners. The grocery list is unchanged.

> **Agent:** I've planned dinners for the week. Would you like me to add the ingredients to your grocery list?
>
> **Parent:** What chores are due tomorrow?
>
> **Agent:** Take out the trash and clean the kitchen.
>
> **Parent:** Yeah, go ahead and add those groceries.

## Two ways to handle the same exchange

| Point in the conversation | Suspend the dinner run | Save the proposal and finish the dinner run |
| --- | --- | --- |
| Agent asks for approval | The dinner run waits with the proposal attached. | A pending proposal survives the completed run. |
| Parent asks about chores | A second run answers while the first waits. | A new run answers and finishes. |
| Parent approves groceries | Match the approval to the waiting run and resume it. | Start a run that finds the proposal and acts on the approval. |

## What to compare later

Start both designs with the same synthetic plan. Restart after the chore answer and before the parent replies. Inspect which runs are open, what the primary store holds and how the reply finds the exact groceries. Verify that no groceries were added early and that delivering the approval twice cannot add them twice.

Then vary one thing at a time.

- Press Stop during the chore lookup. What happens to dinner approval and next Sunday's schedule?
- Replace the dinner plan before the reply. Can the agent tell which version the parent meant?
- Have a different household member reply, or change the parent's permissions. Whose authority does the agent check?

## What we explored

Discussion on 2026-12-30. [Pi Durable's approval gates](../explorations/run-control.md#pi-durable-remembers-the-work) give us an example of suspending a tool. [Fridgedoor's grocery operation](../project.md#what-already-exists) gives us review versions and receipts to investigate for either design. Compare [cancellation](../explorations/cancellation.md), [approval scope](../questions.md#living-with-a-household-over-time) and [permission checks on resume](../decisions/permissions.md) before settling Q88.
