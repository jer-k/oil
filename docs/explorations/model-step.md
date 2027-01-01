# Can Oil rebuild one model step from committed facts?

Experiment on 2027-01-01 · [Issue #2](https://github.com/jer-k/oil/issues/2) · [D25](../decisions/event-recovery.md) · [D26](../decisions/durable-facts.md)

## Setup

The tests supply `PrimaryStore.InMemory` through Blood's `provide`. Each provision owns an ordered history of one synthetic model attempt. A commit validates the next fact and appends it under the same standard library mutex. Reads return owned copies, so the test can rebuild from the recorded facts outside the store's scope. [Native tests](../../agent/model_step_tests.blood)

The thread identifies the household agent's single conversation. Within it, the run identifies accepted work, the turn groups one model response and any tools it requests, the step identifies inference, and the attempt identifies one try at that step. The experiment uses a string for the thread and separate numbers for the other four fields. Both facts carry the full identity so the store can match each outcome to its intent. [Implementation](../../agent/model_step.blood)

The intent saves the fixture model name and its complete input, “Suggest one dinner for Sunday.” After reading back that intent, the test uses the text fixture “Make lentil soup.” as the response and commits the outcome. The store holds these execution facts. Household preferences belong to application memory. [D08](../decisions/storage.md#long-term-memory)

## Expectations and observations

| Expectation | Observed in the native tests |
| --- | --- |
| The intent is visible before a response is recorded. The next fact is the outcome for the same attempt. | The first read contains just the intent. Two later reads each contain the intent followed by the matching outcome. |
| The committed facts are sufficient to rebuild the step without contacting any dependencies. | Outside the layer, both reads rebuild the same completed state, including the saved input and reply. Reconstruction takes only the facts as input and declares no service needs. |
| A history with an intent and no outcome preserves uncertainty. | It rebuilds as `AwaitingOutcome`. An empty history rebuilds as `Empty`. |
| An outcome requires an earlier intent with the same identity. | Committing an outcome before the intent or for another attempt fails. The stored facts stay as they were before each rejected commit. |
| A new provision after discarding the old store has no prior history. | The new stores return empty histories after both the pending and completed cases. Copies read before discarding the store are still usable. |

## Reproduce

Use Blood 0.0.30, compiler revision `b47e811c`, and Clang 22.1.8. [Workspace setup](blood-workspace.md#setup)

From the workspace root, run the tests and static checks.

```sh
BLOOD_OFFLINE=1 BLOOD_TEST_CC=clang BLOOD_NO_VERDICT_CACHE=1 blood test --engine native &&
    BLOOD_OFFLINE=1 blood check &&
    BLOOD_OFFLINE=1 blood lint
```

On Linux x86-64, Blood compiled and ran all three tests natively with a fresh cache in a Linux network namespace with only loopback. Check passed and lint reported zero findings in the same namespace.

## Limits and next question

Here a commit makes the fact visible to reads for the lifetime of the in-memory store. A missing outcome means Oil has no saved response. Provider acceptance requires an external observation. Crash recovery and atomicity across process loss require a persistent store trial. [Issue #9](https://github.com/jer-k/oil/issues/9)

The committed facts are the sole source for the state of this attempt. The identity fields, typed store service and payloads are local choices for the experiment. Run acceptance and completion, additional attempts, request settings, and provider failures need their own examples. ID allocation, commit boundaries for larger transitions, the persistent store interface and the cost of rebuilding longer histories remain open. [Q06, Q09 and Q11](../questions.md#before-choosing-an-execution-model) · [Q45–Q46](../questions.md#storage)

Can a loop give an injected model the prepared request only after the intent commit, then save its reply before returning the direct answer? [Issue #3](https://github.com/jer-k/oil/issues/3)

## What we explored

- The durable-facts exploration identifies independent evidence before and after dispatch. We tried its model-request boundary with one text request and reply, using the attempt identity to join the two facts. [Durable facts](durable-events.md#one-grocery-write)
- D22's retry example informed the separate step and attempt fields. This experiment rejects a response with another attempt number. [Execution vocabulary](../decisions/execution-vocabulary.md)
- Blood's effects guide shows how to supply services through layers. In Blood 0.0.30, `provide` gave each test an independent, mutable store backed by the standard library's `Mutex`. [Blood effects guide](https://github.com/anomalyco/blood/blob/c28f09053cb2fdabfd3bd6ee6aa8222ad3614309/docs/guide/effects.md) · [D36](../decisions/built-in-durability.md) · [D37](../decisions/agent-composition.md)
