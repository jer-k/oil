# D19 · Ship a faux model with Oil

**Agreed on 2026-12-30** · [Architecture](../architecture.md) · [Q28 and Q98](../questions.md#proving-it-works)

Oil will provide a scripted model for offline tests. It implements the [same model interface](model-provider.md) as the live provider. Applications can inject it through [ordinary wiring](dependency-injection.md) and keep the real loop, permission checks, tools and storage.

For example, force a chore deletion request from a child with a full-access agent. Check that application authorization blocks dispatch and that the chore still exists. A live trial with the same household can separately measure how often a model attempts the deletion.

## What we explored

Source review on 2026-12-30. No Oil runtime tests have run.

- [Type O’s Blood model service](https://github.com/oorestisime/type-o/blob/a183c25d0ce76ac4562d199b47b70fe36552dc20/ai/models.blood#L5-L34) has live and fake layers. Its fake selects an answer by counting assistant messages. Retrying an unchanged conversation selects the same answer.
- [Pi’s faux provider](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/ai/src/providers/faux.ts#L516-L545) consumes one entry per request. An entry can inspect the actual input before replying. A retry can therefore produce a different outcome even when the conversation is unchanged.

Applications could write their own model doubles. Shipping one gives Oil and its users a shared way to test tool calls and recovery. Oil takes on the cost of keeping the fake faithful as the provider interface evolves. Revisit its scope if scripts start reproducing provider-specific transport behavior.

The [first model experiment](../explorations/faux-model.md) verifies a sequence of outcomes with request inspection. Response factories and the [division of responsibility on restart](../explorations/eval-dependencies.md#one-retry-across-a-restart) remain open. [D20](eval-package.md) places the harness in a separate first-party package.
