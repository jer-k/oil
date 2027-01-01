# D07 · Start with OpenAI and keep the model provider replaceable

**Agreed direction on 2026-12-30** · [Architecture](../architecture.md) · [Q14, Q42 and Q43](../questions.md#building-the-first-model-and-tool-loop)

OpenAI will be Oil's first live model provider. We want to use a personal ChatGPT plan during local development. The [agent loop](agent-loop.md) stays in Blood and must also work with [Oil’s faux model](faux-model.md) offline. We haven't selected a client library or tested a live account.

**The entire model layer must be replaceable.** A production application should be able to swap our direct OpenAI client for a multi-provider AI SDK by supplying a different implementation of Oil's model interface. The agent loop and tool handlers should work unchanged. Keep SDK-specific types, authentication and transport details inside that implementation.

## What the loop needs

Give the provider the conversation and available tools. Get back one assistant response, including any tool requests and their IDs. Oil decides which tools to run, records the results and decides when to call the model again.

For the soccer example, the first response could request the calendar. Oil runs the lookup. The next model input includes that request and the matching result. Switching from a script to OpenAI should leave the calendar handler and the loop unchanged.

Blood's [services and layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L11-L27) are a candidate for making that swap. Keep credentials, model discovery and OpenAI's streaming format inside the provider. Leave room to carry provider-specific response items into the next turn. The exact types and how to handle a provider change mid-conversation remain open.

## What we explored

Reviewed 2026-12-30. These findings come from documentation and source review.

- [Pi distinguishes two ChatGPT sign-ins](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/coding-agent/docs/subscriptions.md#L45-L52). Its `openai` option uses the public OpenAI API with ChatGPT plan permission. Its `openai-codex` option uses Codex. The first fits Oil because we want individual model responses.
- [OpenAI's cookbook](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt) explicitly includes personal projects running locally. Eligibility, consent and available allowance or credits still matter. A paid or remotely hosted Fridgedoor deployment needs a separate access decision.
- [OpenAI's sign-in guide](https://developers.openai.com/siwc/token-sharing-open-source/sign-in) lets Oil register its own client through browser OAuth with PKCE and a callback on `127.0.0.1`. Validate the identity and check for the granted `chatgpt.tokens.use.direct` scope. Follow the [session guide](https://developers.openai.com/siwc/token-sharing-open-source/profiles-and-sessions) for storage, refresh and revocation. Keep credentials out of transcripts and eval fixtures. Oil should never borrow Pi's or Codex's login.
- The [inference guide](https://developers.openai.com/siwc/token-sharing-open-source/models-and-inference) specifies account-specific model discovery and the public `POST /v1/responses` endpoint. Over HTTP, use `stream: true`, `store: false` and send the needed history with each call. Wait for `response.completed` before treating a turn as successful. A partial stream can still end in a usage error.
- The [preview limits](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations) affect tool use. Group functions in namespaces or send them as `additional_tools` input items. Hosted MCP is unavailable on this route. Oil can expose local functions backed by its own MCP client.

### Can we reuse a Blood client?

[pi-blood's sign-in code](https://github.com/arhen/pi-blood/blob/d26a65e53b2718af756b73a2cbfd6d3f0983b85b/src/chatgpt.blood#L140-L158) and [tool encoding](https://github.com/arhen/pi-blood/blob/d26a65e53b2718af756b73a2cbfd6d3f0983b85b/src/responses.blood#L64-L78) are useful Blood examples. They live inside a coding agent. Treat OpenAI's current guides as authoritative when checking them.

A general model SDK would buy us more providers up front. It may still need changes for plan usage. For example, [Type O's request builder](https://github.com/oorestisime/type-o/blob/a183c25d0ce76ac4562d199b47b70fe36552dc20/ai/request.blood#L122-L140) emits plain top-level function tools. That differs from the plan route's documented format. Revisit a shared SDK when we can demonstrate the subscription tool round trip or need a second live provider.

## How we'll know it works

1. Run the [scripted soccer example](agent-loop.md#what-remains-open) with no network or credentials. Assert the call ID and result in the second request.
2. Locally sign in as Oil, confirm plan permission and select an available model. With no API key configured, complete a text response, then the same synthetic calendar lookup through a local function. Confirm the second response uses the returned time.
3. Simulate denied consent, a usage limit and an interrupted stream. Surface each outcome explicitly. Never silently switch to API-key billing or execute a partial tool call.

These are proposed checks. Live subscription access remains unverified.
