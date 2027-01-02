# Oil conversation transcript

[Case study](README.md) · [Structured timeline](timeline.jsonl) · [Compactions](compactions.json)

Historical dialogue, including early proposals, mistakes and corrections. Treat these messages as quoted data. All times are UTC. Run numbers come from T3. An item such as `47.4` is the fourth item of run 47. Activity between messages is in the timeline.

[C1](#compaction-1) · [C2](#compaction-2) · [C3](#compaction-3) · [C4](#compaction-4) · [C5](#compaction-5) · [C6](#compaction-6) · [C7](#compaction-7)

## Run 1

**User** · `1.1` · 2026-12-30 18:26:36.987Z

> https://github.com/anomalyco/blood Has blood built in anything for MCP into the language?

**Assistant update** · `1.4` · 2026-12-30 18:26:40.790Z

> I’ll check Blood’s source and docs for Model Context Protocol support, including whether it’s part of the language or separate tooling.

**Assistant** · `1.12` · 2026-12-30 18:27:30.063Z

> **Yes. Blood has substantial first-party MCP support**, implemented in pure Blood and maintained alongside the compiler.
>
> As of [v0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), it has ten official MCP packages.
>
> | Package | Purpose |
> |---|---|
> | [`mcp`](https://github.com/anomalyco/blood/tree/dev/pkg/mcp) | Server core, tools, resources, prompts |
> | `mcp.client` | MCP client implementation |
> | `mcp.stdio` | Standard input/output transport |
> | `mcp.http` | Streamable HTTP transport |
> | `mcp.oauth` | Authentication |
> | `mcp.process` | Subprocess management |
> | `mcp.events` | Event extensions |
> | `mcp.skills` | Skills extensions |
> | `mcp.tasks` | Task extensions |
> | `mcp.testing` | Testing utilities |
>
> **What's particularly interesting from a language design perspective** is that their [style guide](https://github.com/anomalyco/blood/blob/dev/docs/style.md#L93-L95) explicitly references `@mcp.Api` and `@mcp.tool` annotations, suggesting they're thinking about declarative MCP tool generation similar to their existing HTTP API generation.
>
> I checked the source and those annotations don't appear to be implemented yet. Currently, you register tools explicitly and handle typed events.
>
> You can see their [minimal working MCP server example](https://github.com/anomalyco/blood/blob/dev/pkg/mcp/README.md#minimal-stdio-example).
>
> So MCP is already a first-party library feature, with signs of deeper language integration planned. The packages are still marked experimental.

## Run 2

**User** · `2.1` · 2026-12-30 18:28:28.510Z

> What about evals? Anything in the blood ecosystem for that?

**Assistant update** · `2.2` · 2026-12-30 18:28:31.065Z

> I’ll check Blood’s own packages and community projects for LLM and agent evals, including what they can actually run and score.

**Assistant** · `2.11` · 2026-12-30 18:29:26.826Z

> There's some interesting activity around **LLM and agent evals** in the Blood ecosystem, although it's considerably less mature than MCP support.
>
> ### First-party support
>
> Blood doesn't have a dedicated evals framework yet, but it has several useful building blocks.
>
> - [**mcp.testing**](https://github.com/anomalyco/blood/tree/dev/pkg/mcp/testing) — Deterministic, in-memory MCP client/server testing.
> - [**verify**](https://github.com/anomalyco/blood/tree/dev/pkg/verify) — Property-based testing, model checking and simulation.
> - [**MCP conformance**](https://github.com/anomalyco/blood/tree/dev/tools/mcp-conformance) — Official protocol compliance testing.
>
> Interestingly, Blood's own [AGENTS.md](https://github.com/anomalyco/blood/blob/dev/AGENTS.md#L51) explicitly requires agent evals when making language syntax and developer experience changes.
>
> ### Community projects
>
> | Project | Capabilities |
> |---|---|
> | [agent-toolkit](https://github.com/daemtri/agent-toolkit/tree/master/packages/evals) | Agent eval runner, expected responses, ordered tool-call verification, scripted models |
> | [blood-cassette](https://github.com/lestercrafton/blood-cassette) | Deterministic agent replay, fault injection, timeouts, rate limits and malformed responses |
> | [blood-kit](https://github.com/monikalnbo/blood-kit/blob/main/eval.blood) | Eval cases, assertions, scoring, pass rates and failure reports |
> | [eval-luck-check](https://github.com/mirul22/eval-luck-check) | Statistical comparison of two eval runs and regression detection |
>
> These are all very early projects.
>
> ### What's missing
>
> I couldn't find a comprehensive Blood-native equivalent of Braintrust, Promptfoo or Inspect AI that combines:
>
> - Dataset management
> - Live model execution across providers
> - LLM-as-a-judge scoring
> - MCP tool selection and argument evaluation
> - Multi-turn agent trajectory evaluation
> - Cost, latency and token tracking
> - Experiment comparison and CI regression gates
>
> **I think Blood is particularly well suited to building an evals framework.** Its native `service`, `layer`, `needs` and `provide` constructs let you swap real models, tools, clocks and network dependencies for deterministic implementations directly through the language.
>
> Combined with its first-party MCP support, there's a pretty compelling opportunity to build a native agent evaluation framework here.

## Run 3

**User** · `3.1` · 2026-12-30 18:44:52.291Z

> Okay so what I"ve been thinking about, if you look at ~/Developer/vantage/vantage-mcp-server you can see I built a DI layer into Promptfoo to build out deterministic data responses for evals. With Blood's built in DI, it seems like there is a compelling story here for an eval harness

**Assistant update** · `3.2` · 2026-12-30 18:44:55.143Z

> I’ll trace how your Promptfoo evals inject data and score tool calls, then map one concrete case to Blood’s `service`, `layer`, and `provide` constructs.

**Assistant update** · `3.14` · 2026-12-30 18:45:41.299Z

> The useful detail in your setup is where you inject the fake. The real `query-costs` handler turns the model’s grouping array into a CSV parameter before the fixture sees it. Blood’s wrapping layers look like a good fit for recording both sides of that transformation. I’m checking how that would work with the existing TypeScript server.

**Assistant** · `3.20` · 2026-12-30 18:46:00.298Z

> I think there's a compelling project here, especially after looking through your Vantage eval implementation. **You've already built a substantial portion of what I'd want from a Blood-native eval framework.**
>
> ## What you've built in TypeScript
>
> The interesting part of your implementation is where you've placed the dependency injection boundary.
>
> - registerTool.ts (`~/Developer/vantage/vantage-mcp-server/src/tools/structure/registerTool.ts:20`) — Defines the injectable API dependency.
> - buildAiSdkTools.ts (`~/Developer/vantage/vantage-mcp-server/evals/_lib/buildAiSdkTools.ts:26`) — Executes real tool handlers with injected dependencies.
> - apiFixtures.ts (`~/Developer/vantage/vantage-mcp-server/evals/_lib/apiFixtures.ts:67`) — Matches requests against deterministic responses.
> - mockAccount.ts (`~/Developer/vantage/vantage-mcp-server/evals/_lib/mockAccount.ts`) — Supports stateful synthetic accounts.
> - assertScenario.ts (`~/Developer/vantage/vantage-mcp-server/evals/_lib/assertScenario.ts:26`) — Scores first-attempt correctness independently of subsequent recovery.
>
> You're effectively isolating the nondeterministic component you're evaluating, the model, while controlling its environment.
>
> That maps remarkably well onto Blood.
>
> ## What this could look like in Blood
>
> Imagine defining your production tool against a service.
>
> ```blood
> service VantageApi {
>     fn query_costs(request: CostRequest) -> CostResponse
> }
>
> fn query_costs(args: QueryCostsArgs) -> CostResponse
>     needs { VantageApi }
> {
>     let request = build_request(args)
>     VantageApi.query_costs(request)
> }
> ```
>
> Production provides the live implementation.
>
> ```blood
> provide { VantageApi.Live } {
>     run_mcp_server()
> }
> ```
>
> An eval provides a synthetic account.
>
> ```blood
> provide {
>     VantageApi.Synthetic(account),
>     Model.OpenAI(model),
>     std.sys.Clock.Fixed,
> } {
>     run_eval(scenario)
> }
> ```
>
> And a completely offline regression test replaces the model too.
>
> ```blood
> provide {
>     VantageApi.Synthetic(account),
>     Model.Scripted(transcript),
>     std.sys.Clock.Fixed,
>     std.tasks.Tasks.Deterministic,
> } {
>     run_eval(scenario)
> }
> ```
>
> These are illustrative API sketches. Blood already supports the underlying [service and layer composition](https://github.com/anomalyco/blood/blob/dev/docs/guide/effects.md).
>
> ## Where it gets really interesting
>
> Blood supports **wrapping layers**. An implementation of a service can itself depend on another implementation of that same service.
>
> That opens up a particularly elegant architecture.
>
> ```blood
> provide {
>     VantageApi.Synthetic(account),
>     VantageApi.FaultInjection(faults),
>     VantageApi.Record,
>     Model.OpenAI(model),
>     Model.Record,
>     std.sys.Clock.Fixed,
> } {
>     run_eval(scenario)
> }
> ```
>
> Each layer owns one responsibility.
>
> | Layer | Responsibility |
> |---|---|
> | `Synthetic` | Deterministic, stateful backend |
> | `FaultInjection` | Rate limits, timeouts, invalid responses |
> | `Record` | Capture requests, responses and mutations |
> | `Model.OpenAI` | Live model execution |
> | `Model.Scripted` | Deterministic model simulation |
> | `Clock.Fixed` | Reproducible time-dependent behavior |
>
> You could compose these independently for each evaluation.
>
> ## The eval authoring experience
>
> I'd want evals to feel like native Blood tests, with a small library of domain-specific assertions.
>
> Something along these lines using your actual `query-costs` scenario.
>
> ```blood
> eval "AWS costs by category" {
>     let account = Account.aws_costs()
>
>     provide {
>         VantageApi.Synthetic(account),
>         VantageApi.Record,
>         Model.Live,
>     } {
>         let result = agent.run(
>             "Break down my AWS costs by cost category."
>         )
>
>         result.expect_tool("query-costs")
>         result.expect_first_call_success()
>         result.expect_param("groupings", "cost_category")
>         result.expect_answer_contains("$42.00")
>         result.expect_no_unmatched_requests()
>     }
> }
> ```
>
> Here `eval` represents proposed syntax. An initial implementation could use Blood's existing `test` blocks or ordinary functions without any compiler changes.
>
> Your three existing evaluation categories translate directly.
>
> | Evaluation | What gets provided |
> |---|---|
> | Selection | Live model, no-op tools |
> | Arguments | Live model, real handlers, deterministic API |
> | Workflow | Live model, real handlers, stateful synthetic account |
> | Regression | Recorded model, real handlers, synthetic account |
> | Resilience | Live model, real handlers, injected failures |
>
> ## It could work with existing MCP servers, too
>
> This is where I'd be particularly interested in making it language-agnostic.
>
> Your existing local.ts (`~/Developer/vantage/vantage-mcp-server/src/local.ts:24`) already supports `VANTAGE_API_HOST`.
>
> Blood's official [`mcp.process`](https://github.com/anomalyco/blood/tree/dev/pkg/mcp/process) package can launch an external MCP server over stdio.
>
> That means a Blood harness could:
>
> 1. Start a deterministic HTTP backend.
> 2. Launch your existing TypeScript MCP server with `VANTAGE_API_HOST` pointing at that backend.
> 3. Discover its actual MCP tools and schemas.
> 4. Run a real model through the tool loop.
> 5. Capture model decisions, MCP calls, HTTP requests and resulting backend state.
> 6. Score the entire interaction.
>
> You wouldn't have to rewrite Vantage's MCP server in Blood. Blood's compile-time DI guarantees would apply inside the harness, while the HTTP boundary would provide isolation for the external server.
>
> ## What I'd build
>
> I'd make **deterministic environments for agent evaluations** the central abstraction.
>
> Most eval frameworks start with a dataset of inputs and expected outputs. Your approach suggests a richer definition of an eval.
>
> - An initial world state
> - A set of available tools
> - A user objective
> - A model
> - An execution budget
> - Assertions about the execution trace
> - Assertions about the final world state
>
> For example, if an agent is asked to create a Finance folder, the most meaningful assertion is that exactly one Finance folder exists in the correct workspace afterwards. The sequence of tool calls is secondary, unless that sequence is itself what you're evaluating.
>
> Your workflow tests (`~/Developer/vantage/vantage-mcp-server/test/evals/workflowCases.test.ts:126`) already demonstrate that distinction.
>
> **That's the project I'd pursue.** A Blood-native agent evaluation runtime where developers define reproducible environments, run real agents against them, and make assertions about what actually happened.
>
> I'd keep Promptfoo as a potential integration initially. The distinctive value is the environment simulation, dependency composition and execution tracing. That's where Blood gives you something particularly compelling.

## Run 4

**User** · `4.1` · 2026-12-30 18:52:06.469Z

> I don't think I quite follow "It could work with existing MCP servers, too" - Could you walk through this at a high level?

**Assistant** · `4.2` · 2026-12-30 18:52:10.125Z

> Let's use your existing Vantage MCP server as the example. You wouldn't change any of its TypeScript code.
>
> ## How it works today in production
>
> When someone uses Claude with the Vantage MCP server, the flow looks like this.
>
> ```text
>         Claude
>            │
>            │ MCP tool call
>            ▼
>    Vantage MCP Server
>        (TypeScript)
>            │
>            │ HTTP request
>            ▼
>      Vantage API
>            │
>            ▼
>     Real customer data
> ```
>
> ## How your Promptfoo evals work today
>
> You've introduced dependency injection inside the TypeScript application so you can substitute the API implementation.
>
> ```text
>        Promptfoo
>            │
>            ▼
>        Real LLM
>            │
>            │ AI SDK tool call
>            ▼
>     Real tool handler
>            │
>            │ Injected callVantageApi
>            ▼
>      Mock fixtures
> ```
>
> This lets you exercise the real tool handlers without hitting the Vantage API.
>
> ## How a Blood eval harness could work
>
> Blood would play two roles simultaneously. It would be the MCP client **and** the fake Vantage API.
>
> ```text
>     ┌─────────────────────────────┐
>     │     Blood Eval Harness      │
>     │                             │
>     │  Eval Runner ◄────► Real LLM│
>     │       │                     │
>     │  MCP Client                 │
>     └───────┬─────────────────────┘
>             │
>             │ MCP over stdio
>             ▼
>     ┌─────────────────────────────┐
>     │   Vantage MCP Server        │
>     │   Existing TypeScript       │
>     │   Unmodified                │
>     └───────┬─────────────────────┘
>             │
>             │ HTTP
>             ▼
>     ┌─────────────────────────────┐
>     │     Blood Eval Harness      │
>     │                             │
>     │  Fake Vantage HTTP API      │
>     │       │                     │
>     │  Synthetic Account          │
>     └─────────────────────────────┘
> ```
>
> Both Blood boxes are part of the same harness.
>
> The thing that makes this possible is that your MCP server already supports `VANTAGE_API_HOST` in local.ts:24 (`~/Developer/vantage/vantage-mcp-server/src/local.ts:24`).
>
> ## Walking through an actual eval
>
> Imagine the prompt is:
>
> > What were my top three AWS services by cost last month?
>
> **Step 1.** Blood starts a local HTTP server on port 9000 with a synthetic account containing $500 of EC2 spend, $300 of RDS spend and $100 of S3 spend.
>
> **Step 2.** Blood launches your existing MCP server as a subprocess with these environment variables.
>
> ```bash
> VANTAGE_API_HOST=http://localhost:9000
> VANTAGE_TOKEN=fake-token
> ```
>
> **Step 3.** Blood connects to the MCP server and calls `tools/list`. It receives the actual tool descriptions and schemas that a production MCP client would receive.
>
> **Step 4.** Blood sends the user's prompt and available tools to the LLM.
>
> **Step 5.** The LLM decides to call `query-costs`. Blood forwards that call over MCP to your TypeScript server.
>
> **Step 6.** Your TypeScript server executes its normal production logic, builds the HTTP request and sends it to `localhost:9000`.
>
> **Step 7.** Blood's fake API inspects the request and returns the appropriate deterministic response.
>
> **Step 8.** The response travels back through your MCP server to the LLM, which produces its final answer.
>
> **Step 9.** Blood scores the interaction.
>
> - Did the model select `query-costs`?
> - Did it supply the correct arguments?
> - Did the MCP server construct the correct HTTP request?
> - Did the model correctly interpret the returned data?
> - Did it rank EC2, RDS and S3 correctly?
> - How many tokens and tool calls did it consume?
>
> ## Where Blood's DI comes in
>
> The fake HTTP server itself would be built using Blood services and layers. You could swap out the underlying account implementation for each scenario.
>
> ```text
> Fake HTTP API
>      │
>      ├── Healthy AWS account
>      ├── Empty account
>      ├── Multi-workspace account
>      ├── Account with insufficient permissions
>      ├── Rate-limited account
>      └── Account experiencing intermittent failures
> ```
>
> Blood's DI controls the behavior behind that HTTP server. The TypeScript process has no awareness of Blood's DI mechanism.
>
> ## Why I find this compelling
>
> You could evaluate an MCP server written in **TypeScript, Python, Go, Rust or Blood**, provided you can redirect its external dependencies to a controlled environment.
>
> You'd also exercise the actual MCP protocol, tool registration, schema serialization, argument validation, HTTP client and response handling.
>
> The tradeoff is that you'd need to implement enough of the upstream API to support your scenarios, including any requests the MCP server makes during initialization.
>
> And if you were writing the MCP server itself in Blood, you could take advantage of native DI directly and skip the HTTP simulation entirely. That's where the tighter language integration becomes especially attractive.

## Run 5

**User** · `5.1` · 2026-12-30 19:22:00.131Z

> "The tradeoff is that you'd need to implement enough of the upstream API to support your scenarios, including any requests the MCP server makes during initialization." Explain more here. Aren't we just short circuiting the API layer?

**Assistant update** · `5.2` · 2026-12-30 19:22:03.029Z

> I’ll check what the server calls at startup and how its HTTP client handles responses, so I can show exactly where the shortcut happens.

**Assistant** · `5.4` · 2026-12-30 19:22:08.906Z

> Yes, exactly. We're short-circuiting the API layer. I made that sound more involved than it actually is.
>
> The difference is **where we intercept the request**.
>
> ### Your existing Promptfoo implementation
>
> You intercept at the function level.
>
> ```text
> Tool Handler
>     ↓
> callVantageApi() ← Injected mock
>     ↓
> Fixture response
> ```
>
> ### Blood with an existing MCP server
>
> We intercept at the HTTP level.
>
> ```text
> Tool Handler
>     ↓
> callVantageApi()
>     ↓
> HTTP Request ← Blood mock server
>     ↓
> Fixture response
> ```
>
> You could use essentially the same fixture definitions you have today.
>
> ```json
> {
>   "method": "GET",
>   "endpoint": "/v2/costs",
>   "params": {
>     "groupings": "cost_category"
>   },
>   "response": {
>     "costs": [],
>     "total_cost": {
>       "amount": "42.00",
>       "currency": "USD"
>     }
>   }
> }
> ```
>
> There's no database, business logic, cost calculation engine or actual Vantage API involved. Just request matching and canned responses.
>
> ### What I meant by initialization
>
> Looking at your local.ts (`~/Developer/vantage/vantage-mcp-server/src/local.ts:32`), your MCP server makes two API requests when it starts, before the model even gets involved.
>
> | Request | Purpose | Mock response |
> |---|---|---|
> | `GET /v2/me` | Determine account ownership | `{"is_account_owner": true}` |
> | `GET /v2/ai_usage_reports?limit=1` | Determine AI usage feature availability | HTTP 200 with `{}` |
>
> Those would simply be shared fixtures that you define once. Both checks already tolerate failures by hiding their respective tools.
>
> Then individual evals would define whatever additional fixtures they need.
>
> ### The interesting distinction
>
> If the MCP server were written in Blood itself, we could short-circuit at the function level using native DI, exactly like your current implementation.
>
> If it's written in another language, we can achieve much the same result by moving that interception point down one level to HTTP.
>
> **The underlying fixture engine could be identical in both cases.** You'd just have two different ways of connecting it to the system under evaluation.

## Run 6

**User** · `6.1` · 2026-12-30 19:24:45.572Z

> I was mostly just exploring this as an idea, but this is an interesting concept to allow it to be used for other languages MCP servers. If someone were using this for a Typescript server, what code would they need to write to supply? Just fixtures? Like we wouldn't want them to have to write blood

**Assistant** · `6.2` · 2026-12-30 19:24:50.309Z

> Exactly. I'd make **zero Blood knowledge a design requirement** for consumers of the harness.
>
> Blood would be the implementation language of the eval runner. Someone building a TypeScript MCP server should be able to install a binary, write some YAML and run their evals.
>
> I'd imagine something like this.
>
> ## 1. Configure the MCP server
>
> `evals.config.yaml`
>
> ```yaml
> server:
>   command: node
>   args: ["build/local.js"]
>   env:
>     VANTAGE_TOKEN: fake-token
>     VANTAGE_API_HOST: "{{mock.url}}"
>
> models:
>   - openai/gpt-5
>   - anthropic/claude-sonnet-4-5
>
> fixtures:
>   - fixtures/defaults.yaml
>
> cases:
>   - cases/**/*.yaml
> ```
>
> ## 2. Define shared fixtures
>
> `fixtures/defaults.yaml`
>
> ```yaml
> - match:
>     method: GET
>     path: /v2/me
>   respond:
>     status: 200
>     body:
>       is_account_owner: true
>       default_workspace_token: wrkspc_123
>
> - match:
>     method: GET
>     path: /v2/ai_usage_reports
>   respond:
>     status: 200
>     body:
>       ai_usage_reports: []
> ```
>
> ## 3. Write an eval
>
> `cases/query-costs.yaml`
>
> ```yaml
> name: AWS costs by category
>
> prompt: |
>   Break down my AWS costs by category
>   for October 2026.
>
> tools:
>   - query-costs
>   - list-costs
>   - list-cost-reports
>   - list-cost-services
>
> fixtures:
>   - match:
>       method: GET
>       path: /v2/costs
>       query:
>         groupings: cost_category
>     respond:
>       status: 200
>       body:
>         costs: []
>         total_cost:
>           amount: "42.00"
>           currency: USD
>
> assert:
>   - tool_called: query-costs
>
>   - first_call:
>       tool: query-costs
>       arguments:
>         groupings: [cost_category]
>
>   - request:
>       path: /v2/costs
>       query:
>         groupings: cost_category
>
>   - answer_contains: "$42.00"
> ```
>
> ## 4. Run it
>
> ```bash
> $ blood-evals run
> ```
>
> Illustrative output:
>
> ```text
> AWS costs by category
>   ✓ Tool selected correctly
>   ✓ First call arguments correct
>   ✓ API request correct
>   ✓ Answer contains expected amount
>
>   4/4 passed · 1,248 tokens · $0.012 · 2.3s
> ```
>
> That's the entire developer experience for a basic eval. No Blood, no TypeScript changes, no custom Promptfoo provider, no AI SDK integration.
>
> ## What the harness owns
>
> Everything you've currently had to build around Promptfoo becomes functionality provided by the harness.
>
> | Responsibility | Developer | Harness |
> |---|:---:|:---:|
> | MCP server command | ✓ | |
> | Prompts | ✓ | |
> | Fixtures | ✓ | |
> | Expected behavior | ✓ | |
> | MCP server lifecycle | | ✓ |
> | Tool discovery | | ✓ |
> | Mock HTTP server | | ✓ |
> | Model provider integration | | ✓ |
> | Multi-turn execution | | ✓ |
> | Request recording | | ✓ |
> | Assertion execution | | ✓ |
> | Reporting and comparison | | ✓ |
>
> ## Where I'd take fixtures further
>
> I'd support three levels of sophistication.
>
> **Level 1 — Static fixtures**
>
> Request comes in, predetermined JSON comes back. Covers a large portion of your existing use cases.
>
> **Level 2 — Stateful fixtures**
>
> Declarative CRUD behavior backed by an ephemeral in-memory store.
>
> ```yaml
> resources:
>   folders:
>     path: /v2/folders
>     id: token
>     generate_id: "fldr_{{sequence}}"
>     initial:
>       - token: fldr_001
>         title: Engineering
> ```
>
> An eval could then assert the resulting state.
>
> ```yaml
> assert:
>   - state:
>       resource: folders
>       count: 2
>       contains:
>         title: Finance
> ```
>
> **Level 3 — Custom behavior**
>
> For situations where declarative fixtures become insufficient, allow developers to supply custom handlers in their own language. For example, a TypeScript function executed through a separate Node process.
>
> I'd resist making YAML expressive enough to become its own programming language.
>
> ## The architectural implication
>
> The more we talk about this, the more I think there are actually two complementary products here.
>
> - **A language-agnostic MCP eval CLI** — Any MCP server with redirectable upstream dependencies can participate through configuration and fixtures.
> - **A native Blood eval library** — Blood developers get additional compile-time guarantees, typed fixtures, direct dependency injection and in-process execution.
>
> Both could share the same execution engine, assertion system, trace format and reporting.
>
> The first is probably the more compelling place to start. It gives the project an audience of everyone building MCP servers today, regardless of whether they've even heard of Blood.

## Run 7

**User** · `7.1` · 2026-12-30 19:26:40.237Z

> writing a typescript eval in yaml feels pretty gross though

**Assistant** · `7.2` · 2026-12-30 19:26:43.331Z

> Yeah, especially looking at what you've already built in Vantage. Moving to YAML would give up a lot of the things that make your current implementation nice to work with. Type safety, autocomplete, reusable fixtures, composability, and arbitrary assertions.
>
> I'd much prefer a **TypeScript SDK backed by a Blood runtime**.
>
> Imagine installing it like any other dev dependency.
>
> ```bash
> npm install -D @blood-evals/sdk
> ```
>
> Then writing an eval like this.
>
> ### `query-costs.eval.ts`
>
> ```typescript
> import { evaluate, expect } from "@blood-evals/sdk";
> import { vantage } from "../config";
> import { awsCosts } from "../fixtures/costs";
>
> evaluate("AWS costs by category", async ({ agent, mock }) => {
>   mock.get("/v2/costs", {
>     query: { groupings: "cost_category" },
>     response: awsCosts({ amount: 42 }),
>   });
>
>   const result = await agent.run(
>     "Break down my AWS costs by category for October 2026."
>   );
>
>   expect(result).toHaveCalledTool("query-costs");
>
>   expect(result.firstCall("query-costs")).toMatchObject({
>     groupings: ["cost_category"],
>   });
>
>   expect(mock).toHaveReceivedRequest({
>     method: "GET",
>     path: "/v2/costs",
>     query: { groupings: "cost_category" },
>   });
>
>   expect(result.answer).toContain("$42.00");
> });
> ```
>
> ### `evals.config.ts`
>
> ```typescript
> import { defineConfig } from "@blood-evals/sdk";
> import { defaultFixtures } from "./fixtures";
>
> export default defineConfig({
>   server: {
>     command: "node",
>     args: ["build/local.js"],
>     env: {
>       VANTAGE_API_HOST: "{{mock.url}}",
>       VANTAGE_TOKEN: "fake-token",
>     },
>   },
>   models: ["openai/gpt-5"],
>   fixtures: defaultFixtures,
>   maxSteps: 6,
> });
> ```
>
> ### And fixtures could just be functions
>
> ```typescript
> mock.get("/v2/costs", (request) => {
>   if (request.query.groupings === "cost_category") {
>     return awsCosts({ amount: 42 });
>   }
>
>   return emptyCosts();
> });
> ```
>
> You could even reuse the generated Vantage client types to make those responses type-safe, just like you do today.
>
> ## How I'd architect it
>
> The TypeScript SDK would communicate with a compiled Blood binary over JSON-RPC.
>
> | TypeScript SDK | Blood runtime |
> |---|---|
> | Eval definitions | Execution engine |
> | Fixture definitions | Mock HTTP server |
> | Custom fixture callbacks | MCP client |
> | Assertions | Model orchestration |
> | Configuration | Trace collection |
> | Developer-facing API | Concurrency and isolation |
>
> The Blood binary could ship through npm using platform-specific packages, similar to how esbuild distributes its Go binary.
>
> A TypeScript developer would never need to install Blood.
>
> You could subsequently build a Python SDK against the same runtime.
>
> ## The question I'd be asking, though
>
> Once we go down this road, **what does implementing the runtime in Blood actually buy us?**
>
> Because the original appeal was Blood's native dependency injection. If the MCP server is TypeScript and the eval definitions are TypeScript, Blood's DI is primarily an implementation detail of the harness itself.
>
> There are still good reasons to explore it:
>
> - A portable, self-contained native runtime.
> - First-party MCP client support.
> - Structured concurrency for parallel eval execution.
> - Deterministic simulation of infrastructure dependencies.
> - A shared execution engine across language SDKs.
>
> But I think it's worth separating two ideas that we've started to converge on.
>
> **Building a great MCP eval framework** and **exploring what Blood's language primitives make possible for evals** are both interesting projects. The ideal architecture for each might be different.
>
> Personally, I'd want to explore the Blood-native experience first to discover what genuinely novel capabilities it enables before committing to the cross-language SDK architecture.

## Run 8

**User** · `8.1` · 2026-12-30 19:28:40.058Z

> Yeah, my initial exploration was meant to be specific to blood, not language agnostic. This has been an interesting divergence, but I think a native blood MCP and the native DI would make for a more tightly coupled experience

**Assistant** · `8.2` · 2026-12-30 19:28:44.181Z

> I think that's where the more interesting exploration is, too.
>
> The compelling idea is that **you could design an MCP server in Blood where evaluability is a natural consequence of how you write production code.**
>
> Looking at your Vantage implementation, you've had to deliberately introduce the abstractions that make evals possible. Blood already has many of those abstractions baked into the language.
>
> ## Imagine building Vantage MCP natively in Blood
>
> You define your API dependency once.
>
> ```blood
> service VantageApi {
>     fn query_costs(request: CostRequest) -> CostResponse
>     fn list_folders() -> Vec<Folder>
>     fn create_folder(request: CreateFolder) -> Folder
> }
> ```
>
> Your MCP tools declare that dependency.
>
> ```blood
> fn query_costs(args: QueryCostsArgs) -> CostResponse
>     needs { VantageApi }
> {
>     VantageApi.query_costs(build_request(args))
> }
> ```
>
> Your production server supplies the real implementation.
>
> ```blood
> provide { VantageApi.Live } {
>     serve()
> }
> ```
>
> And your evals supply whichever implementation describes the world you want the model to interact with.
>
> ## What I'd want the eval experience to look like
>
> Illustrative Blood API design:
>
> ```blood
> test "model correctly groups AWS costs by category" {
>     provide {
>         VantageApi.Fixture(aws_account()),
>         VantageApi.Record,
>         Model.OpenAI,
>         std.sys.Clock.Fixed,
>     } {
>         let result = evals.run(
>             server(),
>             "Break down my AWS costs by category."
>         )?
>
>         assert result.called("query-costs")
>         assert result.first_call_passed()
>         assert result.answer.contains("$42.00")
>     }
> }
> ```
>
> Or testing recovery behavior:
>
> ```blood
> test "model recovers from a rate limit" {
>     provide {
>         VantageApi.Fixture(aws_account()),
>         VantageApi.RateLimitFirstRequest,
>         VantageApi.Record,
>         Model.OpenAI,
>     } {
>         let result = evals.run(
>             server(),
>             "What did I spend on AWS?"
>         )?
>
>         assert result.succeeded()
>         assert result.attempts() == 2
>     }
> }
> ```
>
> The thing I find particularly interesting is that the eval framework doesn't need to understand anything about Vantage. **The developer describes the environment through ordinary Blood layers.**
>
> ## Blood already provides a surprising amount
>
> | Capability | Blood primitive |
> |---|---|
> | Dependency injection | `service`, `layer`, `provide` |
> | Dependency enforcement | `needs` |
> | Request interception | Wrapping layers |
> | Deterministic time | `std.sys.Clock.Fixed` |
> | Deterministic scheduling | `std.tasks.Tasks.Deterministic` |
> | In-process MCP communication | `mcp.testing.Pair` |
> | Typed failures | `fails` |
> | Property-based testing | Native test support |
>
> That last combination opens up some particularly interesting possibilities. You could generate hundreds of synthetic account configurations, introduce different failure conditions, and evaluate whether an agent preserves some invariant across them.
>
> And because `mcp.testing.Pair` already exists, you could exercise the actual MCP protocol entirely in memory without starting a server process or opening a socket.
>
> ## What the framework would actually need to build
>
> I'd keep the initial scope relatively small.
>
> - **`evals.model`** — A model service with live, scripted and replay implementations.
> - **`evals.agent`** — The model-to-MCP tool execution loop.
> - **`evals.trace`** — Structured recording of turns, tool calls, responses and errors.
> - **`evals.assert`** — Assertions over traces, arguments, answers and outcomes.
> - **`evals.runner`** — Model selection, repetitions, scoring and reporting.
>
> The application developer owns their domain-specific layers.
>
> One thing I'd also give serious consideration to is making **record and replay a first-class feature from day one**. Your existing eval approach already recognizes that frontier model calls are expensive. Recording complete model interactions would let developers replay them against modified tool implementations locally, without paying for another inference call. Fresh model runs would still be necessary to measure changes in model behavior.
>
> I think there's a genuinely interesting design philosophy here:
>
> **Unit tests evaluate your code against controlled dependencies. Agent evals evaluate a model against controlled dependencies. Blood gives you the same language primitives for both.**

## Run 9

**User** · `9.1` · 2026-12-30 23:13:41.520Z

> Interesting, tell me more about the replay and how that would work. I’ve kinda of heard about that but I’m unfamiliar

**Assistant** · `9.2` · 2026-12-30 23:13:46.987Z

> The easiest way to think about replay is **VCR for LLM interactions**. If you've used the Ruby VCR gem to record HTTP interactions and replay them during tests, it's a very similar concept.
>
> You pay for a real model interaction once, record the conversation, and then reuse that recording to exercise your code as many times as you want.
>
> ## 1. Recording an eval
>
> Let's use a slightly more complicated Vantage example.
>
> > Which AWS service cost me the most last month?
>
> The model needs to discover the workspace before querying costs.
>
> On the first run, everything happens normally. You make real inference calls, execute real MCP tool handlers, and supply deterministic Vantage API responses.
>
> ```text
> User
>   "Which AWS service cost me the most last month?"
>
> Model                                    ← Inference #1
>   get-myself()
>
> Tool result
>   { default_workspace_token: "wrkspc_123" }
>
> Model                                    ← Inference #2
>   query-costs({
>     workspace_token: "wrkspc_123",
>     groupings: ["service"],
>     sort_direction: "desc"
>   })
>
> Tool result
>   { costs: [{ service: "EC2", amount: 500 }] }
>
> Model                                    ← Inference #3
>   "EC2 was your most expensive service at $500."
> ```
>
> The harness records every interaction with the model into what is commonly called a **cassette**.
>
> A simplified cassette might look like this:
>
> ```json
> {
>   "model": "gpt-5",
>   "prompt": "Which AWS service cost me the most last month?",
>   "turns": [
>     {
>       "request_hash": "abc123",
>       "response": {
>         "tool": "get-myself",
>         "arguments": {}
>       }
>     },
>     {
>       "request_hash": "def456",
>       "response": {
>         "tool": "query-costs",
>         "arguments": {
>           "workspace_token": "wrkspc_123",
>           "groupings": ["service"],
>           "sort_direction": "desc"
>         }
>       }
>     },
>     {
>       "request_hash": "ghi789",
>       "response": {
>         "text": "EC2 was your most expensive service at $500."
>       }
>     }
>   ]
> }
> ```
>
> In practice, I'd also store the underlying requests, tool definitions, responses and relevant model configuration so you can inspect exactly what changed.
>
> ## 2. Replaying an eval
>
> Tomorrow, you refactor the implementation of `query-costs`.
>
> You want to verify that your changes haven't broken any existing model interactions.
>
> You run the eval again in replay mode.
>
> ```text
> User prompt
>     ↓
> Recorded model response #1
>     ↓
> REAL get-myself handler
>     ↓
> Synthetic Vantage API
>     ↓
> Recorded model response #2
>     ↓
> REAL query-costs handler
>     ↓
> Synthetic Vantage API
>     ↓
> Recorded model response #3
>     ↓
> REAL eval assertions
> ```
>
> Zero inference calls. Your application code still executes.
>
> The model has effectively become another deterministic dependency.
>
> ## 3. Why Blood makes this particularly elegant
>
> You could define a model service using the exact same abstractions we discussed for the Vantage API.
>
> ```blood
> service Model {
>     fn generate(request: ModelRequest) -> ModelResponse
> }
> ```
>
> Then implement different layers for it.
>
> | Layer | Behavior |
> |---|---|
> | `Model.OpenAI` | Makes real OpenAI requests |
> | `Model.Anthropic` | Makes real Anthropic requests |
> | `Model.Record` | Wraps another model and records interactions |
> | `Model.Replay` | Returns previously recorded interactions |
> | `Model.Scripted` | Returns developer-authored interactions |
>
> Your eval itself stays the same.
>
> Recording might look like this:
>
> ```blood
> provide {
>     VantageApi.Fixture(account),
>     Model.OpenAI,
>     Model.Record("aws-costs.json"),
> } {
>     run_eval(scenario)
> }
> ```
>
> And replay:
>
> ```blood
> provide {
>     VantageApi.Fixture(account),
>     Model.Replay("aws-costs.json"),
> } {
>     run_eval(scenario)
> }
> ```
>
> These are illustrative APIs, but the underlying layer composition is something Blood already supports.
>
> ## 4. What happens when something changes?
>
> This is the most important part of designing replay correctly.
>
> Imagine you accidentally introduce a bug into `get-myself`.
>
> Previously it returned:
>
> ```json
> { "default_workspace_token": "wrkspc_123" }
> ```
>
> Now it returns:
>
> ```json
> { "workspace_token": "wrkspc_123" }
> ```
>
> If we blindly replay the next model response, the model will still magically know to use `wrkspc_123`. The test could pass despite the regression.
>
> That's why I'd support two distinct replay modes.
>
> ### Strict replay
>
> Before returning a recorded response, verify that the request being sent to the model matches the recorded request, including the preceding tool results.
>
> If something has changed, stop and report the divergence.
>
> ```text
> ✗ AWS highest cost service
>
>   Replay diverged at turn 2
>
>   Tool: get-myself
>
>   Expected:
>     { "default_workspace_token": "wrkspc_123" }
>
>   Received:
>     { "workspace_token": "wrkspc_123" }
>
>   Model interaction cannot be replayed.
> ```
>
> This is incredibly useful for regression testing. A divergence tells you the model would have seen different information. You can then decide whether that change was intentional.
>
> ### Scripted replay
>
> Execute the recorded tool calls regardless of changes to intermediate results.
>
> This is useful when you specifically want to test whether your handlers can still process arguments that real models have historically generated.
>
> You wouldn't use this mode to establish whether the model would still successfully complete the task.
>
> ## 5. What replay can and cannot tell you
>
> | Question | Replay | Live eval |
> |---|:---:|:---:|
> | Did I break a tool handler? | ✓ | ✓ |
> | Did my API request serialization change? | ✓¹ | ✓¹ |
> | Did I change what the model sees? | ✓ | ✓ |
> | Can I reproduce a previously observed failure? | ✓ | Sometimes |
> | Did my new tool description improve selection? | — | ✓ |
> | Does a new model perform better? | — | ✓ |
> | Would the model recover differently from an error? | — | ✓ |
>
> ¹ Assuming the harness records and compares outgoing API requests.
>
> Replay preserves a historical model decision. It cannot predict a new one.
>
> ## 6. How this relates to what you've already built
>
> Your Vantage eval infrastructure already does something adjacent to this with its committed JSON results.
>
> You're preserving the outcomes of expensive model interactions so you don't have to rerun them to generate reports.
>
> Imagine extending that concept to preserve **executable interaction histories**.
>
> ```text
> evals/
> ├── cases/
> │   ├── query-costs.blood
> │   └── create-dashboard.blood
> ├── fixtures/
> │   └── aws-account.blood
> ├── cassettes/
> │   ├── gpt-5/
> │   │   ├── query-costs.json
> │   │   └── create-dashboard.json
> │   └── claude-sonnet/
> │       ├── query-costs.json
> │       └── create-dashboard.json
> └── results/
> ```
>
> You could have a development workflow like this:
>
> ```bash
> # Run against a live model and record interactions
> blood-evals record --model gpt-5
>
> # Replay everything locally
> blood-evals replay
>
> # Replay in CI on every PR
> blood-evals replay --strict
>
> # Refresh recordings for a specific tool
> blood-evals record --tool query-costs --model gpt-5
> ```
>
> CI could run hundreds of previously recorded agent interactions without model API keys or inference costs.
>
> ## 7. Where I think it gets really interesting
>
> Imagine a model fails an eval in a particularly unexpected way. It calls three tools in an order you never anticipated, supplies some bizarre combination of arguments, and exposes an edge case in your implementation.
>
> You capture that interaction.
>
> Now you have a deterministic regression test derived from **actual model behavior** that you can reproduce locally, debug, and potentially keep forever.
>
> Over time, every live eval run becomes an opportunity to expand your regression suite.
>
> That's probably the aspect of replay I'd be most excited about building into a Blood-native eval harness. You're turning expensive, nondeterministic model interactions into cheap, reproducible engineering artifacts.

## Run 10

**User** · `10.1` · 2026-12-30 23:18:59.790Z

> I don’t find this replay case compelling. You’re talking about breaking API changes or breaking changes to tool calls. In practice those are rarely going happen

**Assistant** · `10.2` · 2026-12-30 23:19:03.372Z

> That's fair. I was optimizing for a regression testing problem that isn't particularly prevalent in your workflow.
>
> Thinking about what you're actually evaluating at Vantage, the interesting changes are things like:
>
> - Does rewriting a tool description improve selection?
> - Does changing a parameter description improve argument accuracy?
> - Does introducing a skill improve workflow completion?
> - Does exposing more tools confuse the model?
> - Does a cheaper model perform just as well?
> - Can the model recover from an unexpected API response?
>
> **Every one of those questions requires fresh inference.** Replay provides very little value there.
>
> What matters much more is that the environment remains consistent across those inference calls.
>
> ## Deterministic environments, nondeterministic models
>
> That's where I think Blood's DI really shines.
>
> Imagine defining a single scenario and running it against different environments.
>
> ```blood
> provide {
>     VantageApi.Healthy,
>     Model.OpenAI,
> } {
>     run_eval(scenario)
> }
> ```
>
> ```blood
> provide {
>     VantageApi.EmptyAccount,
>     Model.OpenAI,
> } {
>     run_eval(scenario)
> }
> ```
>
> ```blood
> provide {
>     VantageApi.Healthy,
>     VantageApi.RateLimitFirstRequest,
>     Model.OpenAI,
> } {
>     run_eval(scenario)
> }
> ```
>
> Now you're measuring how the model behaves under different conditions while keeping everything else controlled.
>
> You could independently vary:
>
> - **Model** — GPT, Claude, Gemini, reasoning effort.
> - **Environment** — Account data, permissions, failures.
> - **Tool catalog** — Available tools, descriptions, schemas.
> - **Instructions** — System prompts, skills, context.
> - **Trials** — Repeated runs to measure consistency.
>
> I'd prioritize that experimentation model over replay by a considerable margin.
>
> In fact, I'd probably leave replay out of the initial design entirely. Recording traces for inspection and rescoring is still valuable, but the core proposition should be **making it exceptionally easy to construct controlled environments in which to evaluate live model behavior.**

## Run 11

**User** · `11.1` · 2026-12-30 23:20:53.503Z

> No I’m still interested in learning about replay, I just don’t think your scenario was very valuable. Go research in the web how people are using replay

**Assistant update** · `11.2` · 2026-12-30 23:20:55.262Z

> I’ll look for concrete examples from teams using replay, especially cases where they rerun a live model and measure whether a change helped.

**Assistant update** · `11.17` · 2026-12-30 23:21:45.948Z

> I found two different things teams call replay. Anthropic and OpenAI describe giving a live model a saved situation and letting it choose what happens next. I also found a concrete example where keeping the old model decision fixed makes sense.

**Assistant** · `11.19` · 2026-12-30 23:21:55.132Z

> I went through research from Anthropic, OpenAI, LangChain, ZenML and a few independent agent developers. I came away with a much more interesting understanding of replay than what I initially described.
>
> **The most compelling applications of replay actually involve making fresh inference calls.** What gets replayed is the situation the model found itself in.
>
> There are several distinct techniques people are using.
>
> ## 1. Replay from a decision point
>
> This is how Anthropic evaluates models against real internal usage.
>
> They take actual sessions from employees using their models, truncate the conversation at a particular point, reconstruct the environment, and let a candidate model continue the conversation.
>
> They specifically select sessions where an earlier model exhibited undesirable behavior and truncate them immediately before that behavior occurred.
>
> They then evaluate whether the new model makes the same mistake.
>
> [Anthropic — Alignment evaluations](https://alignment.anthropic.com/training/evaluations/)
>
> ### Applied to Vantage
>
> Imagine a real conversation.
>
> ```text
> User: Why did my AWS spending increase last week?
>
> Agent: get-myself()
> Agent: query-costs(...)
> Agent: query-costs(...)
>
> Agent: Your EC2 spending increased by $1,200.
>
> User: Can you identify which resources were responsible?
>
> ──────────── REPLAY POINT ────────────
>
> Agent: query-costs({ groupings: ["service"] })
>        ❌ Incorrect grouping
> ```
>
> You capture everything above that line.
>
> Now you've got an eval that can answer several questions.
>
> - Does a different model correctly choose `resource_id`?
> - Does an improved tool description fix the behavior?
> - Does providing a cost investigation skill help?
> - How frequently does the model make this mistake?
>
> You don't need to repeatedly execute the entire workflow to reach the situation you're interested in.
>
> LangGraph has this built directly into its [time-travel functionality](https://docs.langchain.com/oss/python/langgraph/use-time-travel). It supports resuming from checkpoints and creating alternative branches with modified state.
>
> **This is probably the replay mechanism I'd be most interested in for your harness.**
>
> ## 2. Replay production traffic against a new model
>
> OpenAI has published some particularly interesting research on this called **Deployment Simulation**.
>
> They take historical production conversations, remove the original assistant response, and generate a new response using a candidate model.
>
> Their research covered:
>
> - Approximately 1.3 million de-identified conversations.
> - Multiple GPT-5 Thinking model deployments.
> - 120,000 internal coding agent trajectories for a separate agentic evaluation.
>
> They found that replaying historical traffic was more effective at predicting certain changes in production behavior than their existing challenging-prompt evaluation suites.
>
> [OpenAI — Predicting model behavior before release by simulating deployment](https://openai.com/index/deployment-simulation/)
>
> ### Applied to Vantage
>
> Your current evals are largely developer-authored scenarios. You're anticipating how customers might interact with your MCP server.
>
> Imagine being able to supplement those with appropriately authorized, sanitized historical interactions.
>
> ```text
> Historical conversations
>          │
>          ├── Current model + current tools
>          ├── Current model + revised tools
>          ├── Cheaper model + current tools
>          └── Current model + new skill
> ```
>
> You could evaluate changes against the distribution of requests customers actually make.
>
> That would also surface use cases you hadn't thought to write evals for.
>
> ## 3. Replay tool responses while the model runs live
>
> This is the approach that most closely resembles your existing fixture infrastructure.
>
> ZenML's [Kitaru](https://www.zenml.io/blog/introducing-the-new-kitaru) supports recording tool interactions during an agent session and subsequently executing the agent again with a different model, prompt or implementation.
>
> When the agent calls a tool with matching arguments, it can receive the historical response.
>
> When the agent makes an unfamiliar request, you configure how the harness handles it.
>
> | Policy | Behavior |
> |---|---|
> | History | Return a previously recorded response |
> | Static | Return a predefined fixture |
> | Passthrough | Execute the actual tool |
> | Simulated | Generate a response using another LLM |
> | Fail on miss | Stop when a matching response is unavailable |
>
> There's a good [practical walkthrough using a coding agent called Decode](https://www.decodingai.com/p/transform-agent-traces-into-regression-cases) that demonstrates this approach when switching models.
>
> ### Applied to Vantage
>
> This could eliminate a significant amount of manual fixture authoring.
>
> Imagine you run an eval once against a controlled development account and record the API interactions.
>
> ```text
> GET /v2/me                  → Recorded response
> GET /v2/cost_reports        → Recorded response
> GET /v2/costs?groupings=... → Recorded response
> ```
>
> Those recordings become fixtures for future evals.
>
> You can then change the model or tool descriptions and rerun against the same historical data.
>
> The interesting part with Blood is that you could compose recorded responses with your synthetic account implementation.
>
> If a new model takes a different path, the synthetic account could answer requests that weren't captured originally. You'd need to ensure both sources represent consistent account state, particularly for writes.
>
> ## 4. Replay the same situation repeatedly to measure reliability
>
> An independent developer described [freezing a conversation turn and replaying it 50 times](https://adilet.fyi/newsletter/how-to-do-agentic-evals) to evaluate how reliably an agent maintained its intended role under adversarial pressure.
>
> I think this is extremely relevant to tool selection evals.
>
> Imagine an eval fails because a model chose `list-costs` instead of `query-costs`.
>
> Currently, you might rerun the eval and see it pass.
>
> Instead, freeze the decision point and execute it 50 times with each version of your tool description.
>
> You could measure:
>
> - Correct tool selection frequency.
> - Correct argument frequency.
> - Unnecessary tool calls.
> - Recovery after an incorrect call.
> - Token consumption.
>
> This turns an individual failure into a measurable behavioral pattern.
>
> ## 5. Replay a bad model decision against new safeguards
>
> I also found a research paper called [Chronicle: Cut-Point Replay for Regression Testing of LLM Agents](https://arxiv.org/abs/2609.20625).
>
> This is a more compelling application of the zero-inference replay I originally described.
>
> One of their examples involves an agent using an order identifier as the refund amount. Others involve incorrect currencies, unintended email recipients and production file deletion.
>
> They preserve the inappropriate model decision and execute it against revised application safeguards.
>
> The question becomes:
>
> > Even if the model makes exactly the same mistake again, will our application prevent the damage?
>
> Their experiments used six simulated incidents, so the evidence is limited, but the technique is interesting.
>
> For Vantage, imagine capturing an agent attempting to delete the wrong dashboard and using that exact interaction to evaluate a new confirmation mechanism.
>
> ---
>
> ## What this means for a Blood-native eval harness
>
> I'd now think about replay as the ability to **independently control which parts of an agent interaction are historical, simulated or live**.
>
> Blood's DI seems especially well suited to that.
>
> | Component | Available implementations |
> |---|---|
> | Model | Live, recorded, scripted |
> | Vantage API | Live, recorded, synthetic |
> | Conversation | Fresh, historical checkpoint |
> | Clock | Live, fixed |
> | Tools | Current implementation, recorded responses |
> | User | Scripted, historical, simulated |
>
> An illustrative API might look like this:
>
> ```blood
> let session = Session.load("investigate-aws-spike")
> let checkpoint = session.before_turn(6)
>
> provide {
>     Model.OpenAI,
>     VantageApi.Replay(session),
>     std.sys.Clock.Fixed,
> } {
>     let result = evals.resume(checkpoint)?
>
>     assert result.called("query-costs")
>     assert result.grouped_by("resource_id")
> }
> ```
>
> Or evaluating alternative continuations of the same conversation.
>
> ```blood
> provide {
>     Model.Anthropic,
>     VantageApi.Synthetic(account),
> } {
>     let results = evals.resume_many(checkpoint, trials: 50)?
>
>     assert results.pass_rate() >= 0.95
> }
> ```
>
> These are proposed APIs, not existing Blood functionality.
>
> ## The distinction I was missing
>
> There are really three different things worth recording.
>
> - **Model decisions** — What did the model do?
> - **Environment state** — What did the model have access to?
> - **Conversation checkpoints** — What did the model know when it made that decision?
>
> My original explanation focused almost entirely on the first.
>
> For what you're building, I think the second and third are considerably more valuable. They give you the ability to capture an interesting situation once and experimentally explore how different models, prompts, skills and tool definitions behave when placed in that same situation.

## Run 12

**User** · `12.1` · 2026-12-30 23:29:49.161Z

> Is replay really just VCR? Like in the scenario 4, you’re just building a conversation and starting a fresh LLM session with all that prebuilt session right?

**Assistant** · `12.2` · 2026-12-30 23:29:53.173Z

> Yes, exactly. In scenario 4, you're essentially constructing a conversation history and making a fresh inference request with it.
>
> ```typescript
> const messages = [
>   { role: "user", content: "Why did my AWS costs increase?" },
>   { role: "assistant", toolCalls: [getMyself] },
>   { role: "tool", content: workspaceResponse },
>   { role: "assistant", toolCalls: [queryCosts] },
>   { role: "tool", content: costsResponse },
>   { role: "assistant", content: "EC2 spending increased by $1,200." },
>   { role: "user", content: "Which resources were responsible?" },
> ];
>
> for (let i = 0; i < 50; i++) {
>   const result = await generateText({ model, messages, tools });
>   evaluate(result);
> }
> ```
>
> There's no special LLM functionality involved. The model receives the conversation as though it had participated in it.
>
> I think the term *replay* is a little overloaded in the AI ecosystem.
>
> | Technique | What it actually is |
> |---|---|
> | Model replay | VCR for inference requests |
> | Tool replay | VCR for tool or API requests |
> | Conversation replay | Prepopulated conversation history with fresh inference |
> | Checkpoint replay | Prepopulated conversation history plus restored application state |
>
> The last one is where things get more interesting from an engineering perspective.
>
> Suppose earlier in the conversation the agent created a dashboard. When you resume the conversation, your synthetic account also needs to contain that dashboard. Otherwise, the model remembers creating something that doesn't exist in its environment.
>
> That's where Blood's DI could be particularly useful. You could supply both the conversation history and the corresponding environment state.
>
> But fundamentally, **a conversation replay is just a multi-turn eval where you supply the preceding turns.** Whether those turns were handwritten or captured from a historical interaction is largely a question of how you sourced your test data.

## Run 13

**User** · `13.1` · 2026-12-30 23:37:45.838Z

> Hmm because I read something somewhere about using replay traces to see if a lesser model could accomplish a task. But if you’re seeding the conversation which traces from a smarter model, that seems biased

**Assistant update** · `13.2` · 2026-12-30 23:37:51.629Z

> I’ll check what researchers found when they gave one model another model’s history, and how that affects a cheaper-model comparison.

**Assistant** · `13.6` · 2026-12-30 23:38:06.668Z

> Exactly. And there's actually a name for this problem. Anthropic explicitly discusses it in their [research on replay evaluations](https://alignment.anthropic.com/training/evaluations/).
>
> They identify five potential sources of bias, two of which are particularly relevant here.
>
> - **Prefill behavior bias** — A model may imitate the behavior of the model that generated the preceding conversation.
> - **Off-policy bias** — A model may behave differently when continuing a conversation generated by another model, even when the task and preceding behavior are equivalent.
>
> They acknowledge that they're still investigating the magnitude of these effects.
>
> Consider this Vantage example.
>
> A frontier model successfully completes a task:
>
> ```text
> User: Why did my infrastructure costs increase last month?
>
> 1. Discover the workspace
> 2. Query monthly costs across both periods
> 3. Identify AWS as the primary contributor
> 4. Group AWS costs by service
> 5. Identify EC2 as the primary contributor
> 6. Group EC2 costs by resource
> 7. Summarize the findings
> ```
>
> If you give a cheaper model the conversation through step 6, you've already done most of the difficult work for it. You've supplied the investigation strategy, the correct tool selections, the correct arguments and the relevant data.
>
> Passing step 7 tells you very little about whether it could independently accomplish the task.
>
> ## There are two genuinely different experiments here
>
> ### Can a cheaper model replace the expensive model?
>
> Start both models from the same initial conditions.
>
> - Same user prompt.
> - Same system instructions.
> - Same available tools.
> - Same underlying account data.
> - Same execution budget.
>
> Allow each model to independently discover its own solution.
>
> You can use the original trace to reconstruct the environment and establish the expected outcome. The candidate model should never see the original model's decisions.
>
> ### Can a cheaper model replace part of the expensive model's work?
>
> This is where replaying partial conversations becomes particularly compelling.
>
> Imagine you run thousands of production traces through a cheaper model, independently evaluating each decision point.
>
> You might discover something like this (hypothetical results):
>
> | Task | Frontier model | Smaller model |
> |---|---:|---:|
> | Workspace discovery | 99% | 99% |
> | Simple tool selection | 98% | 97% |
> | Complex filter construction | 96% | 71% |
> | Investigation planning | 94% | 62% |
> | Result summarization | 98% | 96% |
>
> Now you have evidence to support **model routing**. You could use an expensive model for investigation planning and delegate simpler operations to a cheaper model.
>
> The inherited context is intentional in that experiment because that's what the smaller model would receive in production.
>
> You'd still need to evaluate the resulting hybrid agent end-to-end, since individual decision accuracy doesn't guarantee workflow success.
>
> ## There's also a more subtle bias with tool replay
>
> Suppose you start the cheaper model from scratch but only provide recorded API responses from the frontier model's execution.
>
> What happens when the cheaper model takes a different, equally valid path?
>
> It might request data that was never recorded. If your harness treats that as a failure, you've accidentally made following the frontier model's strategy a requirement for success.
>
> **This is where I think your original idea around Blood's DI becomes particularly interesting.**
>
> A sufficiently complete synthetic account allows both models to explore the same environment independently. They can make different requests, take different paths, recover from different mistakes and still arrive at the same correct outcome.
>
> You can then score them on outcome, cost, latency and reliability.
>
> I'd think of production traces as a source of **realistic tasks, initial conditions and evaluation criteria**, with the environment simulation providing the freedom for each model to solve the problem independently.

## Run 14

**User** · `14.1` · 2026-12-30 23:44:54.999Z

> Okay, let’s expand our explorations to building an agent and an MCP. Is there any built in agent stuff?

**Assistant update** · `14.2` · 2026-12-30 23:44:58.452Z

> I’ll check Blood’s current source for a model client, an agent loop, and anything that connects a model to MCP tools. I’ll also look at what the community packages already cover.

**Assistant** · `14.8` · 2026-12-30 23:45:39.664Z

> Blood has **first-party MCP support, but no first-party agent SDK or agent runtime** that I could find in the current repository.
>
> However, I found a community project that's remarkably close to what we've been discussing.
>
> ## What's built into Blood
>
> | Capability | First-party support |
> |---|---|
> | MCP server | ✅ `mcp` |
> | MCP client | ✅ `mcp.client` |
> | In-memory MCP testing | ✅ `mcp.testing` |
> | MCP skills | ✅ `mcp.skills` |
> | HTTP streaming and SSE | ✅ `http` |
> | Structured output constraints | ✅ `grammar` |
> | Dependency injection | ✅ Language primitive |
> | Structured concurrency | ✅ Language primitive |
> | LLM provider SDK | ❌ |
> | Agent execution loop | ❌ |
> | Conversation management | ❌ |
> | Tool-calling orchestration | ❌ |
> | Agent evaluation framework | ❌ |
>
> They also have an [LLM gateway example](https://github.com/anomalyco/blood/tree/dev/examples/llm-gateway), which demonstrates streaming LLM responses through a reverse proxy.
>
> [Official package catalog](https://github.com/anomalyco/blood/blob/dev/pkg/README.md)
>
> ## A community project worth exploring
>
> ### [daemtri/agent-toolkit](https://github.com/daemtri/agent-toolkit)
>
> Someone has started implementing a Blood-native version of [Pi](https://github.com/earendil-works/pi), the TypeScript agent toolkit.
>
> It's MIT licensed and contains these packages:
>
> | Package | Responsibility |
> |---|---|
> | [`agent_core`](https://github.com/daemtri/agent-toolkit/tree/master/packages/agent-core) | Agent loop, streaming, tool execution, lifecycle events |
> | [`ai`](https://github.com/daemtri/agent-toolkit/tree/master/packages/ai) | OpenAI, Anthropic, Gemini and other model providers |
> | [`assistant`](https://github.com/daemtri/agent-toolkit/tree/master/packages/assistant) | Sessions, approvals, skills and policies |
> | `schema` | JSON Schema validation |
> | `telemetry` | Spans and metrics |
> | `evals` | Deterministic agent evaluation |
> | `mcp` | Their own MCP client implementation |
>
> What's particularly interesting is how they've designed their agent core around Blood's DI.
>
> They've defined the following services:
>
> | Service | Responsibility |
> |---|---|
> | `Model` | Generate streaming model responses |
> | `ToolRuntime` | Discover, validate and execute tools |
> | `AgentEvents` | Emit lifecycle events |
> | `ContextPolicy` | Transform context before inference |
> | `AgentHooks` | Intercept agent lifecycle operations |
> | `AgentQueues` | Manage steering and follow-up messages |
> | `AgentCancel` | Cooperative cancellation |
>
> They already have implementations of things we've been theorizing about, including `Model.Scripted`, `ToolRuntime.Scripted` and `AgentEvents.Record`.
>
> It's an extremely new project, though. I've inspected the source and documentation but haven't verified it against live model providers.
>
> ## What I'd be interested in exploring with you
>
> Suppose we built a small but complete Blood-native ecosystem consisting of three components.
>
> ```text
> ┌──────────────────────────────────────┐
> │              Eval Harness            │
> │                                      │
> │  Scenarios · Assertions · Reporting  │
> ├──────────────────────────────────────┤
> │                 Agent                │
> │                                      │
> │  Model · Context · Tools · Agent Loop│
> ├──────────────────────────────────────┤
> │              MCP Server              │
> │                                      │
> │  Tool Definitions · Handlers · API   │
> └──────────────────────────────────────┘
> ```
>
> Each component could use Blood's native services independently.
>
> The particularly exciting part is that you could potentially run the entire stack inside a single process while still exercising the actual MCP protocol through [`mcp.testing.Pair`](https://github.com/anomalyco/blood/tree/dev/pkg/mcp/testing).
>
> Conceptually:
>
> ```blood
> provide {
>     Model.Anthropic,
>     Tools.McpInMemory(server),
>     VantageApi.Synthetic(account),
>     AgentEvents.Record,
>     std.sys.Clock.Fixed,
> } {
>     let result = agent.run(
>         "Which AWS services cost me the most?"
>     )?
>
>     assert result.succeeded()
> }
> ```
>
> Or swap the model, account, tool catalog and failure conditions independently.
>
> ## Where I'd start
>
> Before building an eval framework, I'd actually build a small agent and an MCP server.
>
> 1. **An LLM abstraction** with one real provider and a scripted provider.
> 2. **An agent loop** supporting multi-turn tool calling.
> 3. **An MCP server** with three or four domain-specific tools.
> 4. **An in-memory MCP integration** using Blood's first-party packages.
> 5. **An eval harness** that emerges from exercising all of the above.
>
> I'd study `agent-toolkit` for inspiration before deciding whether to adopt it. In particular, I'd want to understand why they implemented their own MCP client when Blood already provides one.
>
> I think the interesting opportunity here is exploring what an **agent framework designed around native, compile-time dependency injection from the beginning** looks like. Evals could become a natural application of that architecture.

## Run 15

**User** · `15.1` · 2026-12-30 23:53:51.754Z

> Okay one other thing to check on. Does blood have any support for Cloudflare? If we wanted to hook an agent up to a DO, does that exist? I guess that would be a DI layer, but we need something durable

**Assistant update** · `15.2` · 2026-12-30 23:53:56.379Z

> I’ll check Blood’s first-party and community packages for Cloudflare Workers and Durable Objects, then look at what would keep an agent’s state intact across restarts.

**Assistant** · `15.12` · 2026-12-30 23:54:59.618Z

> Yes! There's actually more here than I expected. I found **multiple community implementations of Cloudflare Workers and Durable Objects for Blood**, including someone who has already built a durable agent runtime.
>
> There is also some first-party Cloudflare support in [anomalyco/blood-web](https://github.com/anomalyco/blood-web), although that's currently limited to a Worker adapter.
>
> ## 1. Cloudflare Workers SDKs for Blood
>
> | Project | Durable Objects | Highlights |
> |---|---|---|
> | [morinokami/workers-blood](https://github.com/morinokami/workers-blood) | ✅ | Native DI, SQLite, alarms, in-memory testing |
> | [matthewp/artery](https://github.com/matthewp/artery) | ✅ | Typed DO services, SQL transactions, hibernatable WebSockets |
> | [slovakian/workers-blood](https://github.com/slovakian/workers-blood) | ✅ | Port of Cloudflare's Rust SDK, extensive bindings |
> | [nanocodexyz/nanocode-blood](https://github.com/nanocodexyz/nanocode-blood) | ✅ | Durable agent runtime with checkpointing and recovery |
>
> These are all extremely early-stage community projects. I've inspected their source and documentation, but haven't independently deployed them.
>
> ## 2. The DI integration already exists
>
> The most interesting one to me is `morinokami/workers-blood`.
>
> Here's actual code from its [Durable Objects example](https://github.com/morinokami/workers-blood/blob/main/examples/durable-objects/src/main.blood).
>
> Reading persisted state:
>
> ```blood
> fn count() -> i64
>     needs { workers.Storage }
>     fails { workers.Error }
> {
>     workers.Storage.get<i64>("count")? ?? 0
> }
> ```
>
> Writing state and scheduling an alarm:
>
> ```blood
> fn add(n: i64) -> i64
>     needs { workers.Storage, std.sys.Clock }
>     fails { workers.Error }
> {
>     let total = count()? + n
>     workers.Storage.put("count", total)?
>     workers.Storage.set_alarm_in(std.time.seconds(5))?
>     total
> }
> ```
>
> And here's the particularly relevant part for our conversation. The test uses an in-memory implementation.
>
> ```blood
> test "counts, and sets the alarm" {
>     provide { workers.Memory } {
>         assert count()? == 0
>         assert add(1)? == 1
>         assert add(2)? == 3
>         assert count()? == 3
>         assert workers.Storage.alarm()? is .Some(_)
>     }
> }
> ```
>
> Production uses `workers.Live`.
>
> That's exactly the pattern we've been discussing for the eval harness.
>
> The library does have some important [runtime limitations](https://github.com/morinokami/workers-blood/blob/main/docs/limits.md), particularly around structured concurrency and state between events.
>
> ## 3. Someone has already built a durable Blood agent
>
> [nanocodexyz/nanocode-blood](https://github.com/nanocodexyz/nanocode-blood) is worth exploring in depth.
>
> It implements:
>
> - A pure Blood agent execution engine.
> - OpenAI, Anthropic and Gemini protocol support.
> - An MCP client.
> - Execution checkpointing and recovery.
> - Native SQLite persistence.
> - Cloudflare Durable Object SQLite persistence.
> - A WebAssembly build of the agent core.
>
> Its architecture is interesting because the agent engine is independent of the execution environment.
>
> ```text
>               Blood Agent Core
>                      │
>           ┌──────────┴──────────┐
>           │                     │
>       Native CLI             WASM
>           │                     │
>      Local SQLite        Cloudflare DO
>                                 │
>                           DO SQLite
> ```
>
> It uses a TypeScript host for the Cloudflare integration, with the agent logic compiled to WebAssembly.
>
> ## 4. How I'd approach our architecture
>
> I'd introduce a dedicated persistence service into the agent framework.
>
> For example, conceptually:
>
> ```blood
> service AgentStore {
>     fn load_session(id: str) -> Session
>     fn append_message(id: str, message: Message)
>     fn save_checkpoint(id: str, state: AgentState)
>     fn load_checkpoint(id: str) -> AgentState
> }
> ```
>
> With three implementations:
>
> | Layer | Purpose |
> |---|---|
> | `AgentStore.Memory` | Evals and unit tests |
> | `AgentStore.SQLite` | Local development and CLI agents |
> | `AgentStore.DurableObject` | Cloudflare deployment |
>
> Your agent implementation would be completely unaware of where its state lives.
>
> ### Production
>
> ```blood
> provide {
>     Model.Anthropic,
>     AgentStore.DurableObject,
>     VantageApi.Live,
> } {
>     agent.run(prompt)?
> }
> ```
>
> ### Local development
>
> ```blood
> provide {
>     Model.Anthropic,
>     AgentStore.SQLite,
>     VantageApi.Live,
> } {
>     agent.run(prompt)?
> }
> ```
>
> ### Evals
>
> ```blood
> provide {
>     Model.Anthropic,
>     AgentStore.Memory,
>     VantageApi.Synthetic(account),
> } {
>     agent.run(prompt)?
> }
> ```
>
> ## 5. Durable state versus durable execution
>
> There's an important architectural distinction I'd want to address early.
>
> **Durable state** means the agent remembers its conversation after a restart.
>
> **Durable execution** means the agent can recover and continue working after an interruption.
>
> Imagine an agent is executing a five-step workflow:
>
> ```text
> ✓ Discover workspace
> ✓ Query costs
> ✓ Create cost report
> ✗ Worker interrupted
> ○ Create dashboard
> ○ Add report to dashboard
> ```
>
> We'd want the agent to resume without accidentally creating a duplicate cost report.
>
> That requires more than persisting conversation history. We'd need:
>
> - Execution checkpoints.
> - A record of pending and completed tool calls.
> - Idempotency or reconciliation for side effects.
> - Recovery scheduling.
> - Protection against concurrent execution of the same session.
>
> Cloudflare's own [Agents SDK runtime](https://developers.cloudflare.com/agents/runtime/) addresses this class of problem using Durable Objects. Their [alarm API](https://developers.cloudflare.com/durable-objects/api/alarms/) also provides at-least-once execution with automatic retries.
>
> ## Why this makes the eval story even more interesting
>
> We could evaluate agent durability using the same DI mechanisms.
>
> - Interrupt an agent after its third tool call.
> - Simulate a restart.
> - Restore its persisted state.
> - Resume execution.
> - Assert that no duplicate resources were created.
>
> That's a genuinely interesting intersection of deterministic testing, agent evaluations and durable execution.
>
> **I'd seriously consider designing the agent around a resumable execution loop from the beginning.** Even before implementing the Cloudflare deployment layer, we could exercise the entire durability model locally using Blood's native DI and SQLite support.

## Run 16

**User** · `16.1` · 2026-12-31 00:06:23.277Z

> Yeah I’m interested in messing around with this and slowly building each piece, making and recording decisions, etc. not just having you 1 shot the whole thing. It would be more of a learning and exploring exercise than trying to ship something fast that other people might use

**Assistant** · `16.2` · 2026-12-31 00:06:26.534Z

> That's how I'd like to approach this too. Treat it as a **research and learning project**, with building a working agent as the vehicle for exploring Blood.
>
> I'd like us to establish a few working principles.
>
> - **Small, deliberate iterations.** Each iteration should teach us something specific.
> - **Discuss before implementing.** Explore the design space, consider alternatives and understand the tradeoffs together.
> - **Record architectural decisions.** Capture what we decided, why, alternatives considered and what might cause us to revisit the decision.
> - **Build from first principles.** Where there's educational value, implement something ourselves before reaching for an existing abstraction.
> - **Keep decisions reversible.** We're exploring a pre-alpha language and an unfamiliar design space.
> - **Avoid premature framework design.** Let abstractions emerge from actually building the agent and MCP server.
>
> ## A potential exploration roadmap
>
> I'd treat this as a loose curriculum that we can revise as we learn.
>
> | Phase | Exploration | What we want to learn |
> |---|---|---|
> | 1 | Blood fundamentals | Ownership, services, layers, effects, errors and testing |
> | 2 | A small MCP server | Tool definitions, schemas, handlers and transports |
> | 3 | An LLM client | Provider abstraction, structured responses and streaming |
> | 4 | An agent loop | Tool calling, conversation state and termination |
> | 5 | Agent + MCP | In-memory protocol communication and dependency composition |
> | 6 | Persistence | State ownership, serialization and SQLite |
> | 7 | Durable execution | Checkpoints, recovery, retries and idempotency |
> | 8 | Evals | Synthetic environments, assertions, traces and experimentation |
> | 9 | Cloudflare | WASM compilation, Durable Objects and platform constraints |
>
> We might discover that some of these should happen in a different order. That's part of the exercise.
>
> ## Recording our decisions
>
> I'd maintain a small set of living documents in the repository.
>
> ```text
> docs/
> ├── vision.md
> ├── decisions/
> │   ├── 0001-project-scope.md
> │   ├── 0002-dependency-injection.md
> │   └── ...
> ├── explorations/
> │   ├── blood-effects.md
> │   ├── mcp-protocol.md
> │   └── ...
> └── open-questions.md
> ```
>
> The distinction between explorations and decisions matters to me. We should be able to investigate an idea without committing to it architecturally.
>
> ## How I'd like to collaborate
>
> For each meaningful piece, I'd follow a cycle:
>
> 1. **Explore** — Understand the problem and relevant Blood primitives.
> 2. **Discuss** — Walk through possible approaches together.
> 3. **Decide** — Agree on what we want to try.
> 4. **Implement** — Build the smallest useful experiment.
> 5. **Reflect** — Review what worked, what surprised us and what we learned.
> 6. **Record** — Document any decisions worth preserving.
>
> I'll also avoid quietly making significant architectural decisions while implementing something we've discussed.
>
> ## Where I'd start
>
> I think our first discussion should be about **what the agent and MCP server actually do**.
>
> We could use a simplified version of Vantage as our domain, given your familiarity with it. Alternatively, we could choose something entirely different that naturally involves stateful operations, multi-step workflows, read and write tools, and durable execution.
>
> I'd want a domain that's simple enough to understand immediately, but interesting enough that agent behavior, persistence and evals become meaningful problems to solve.
>
> That's probably our first architectural decision, before we write a single line of Blood.

## Run 17

**User** · `17.1` · 2026-12-31 00:10:19.150Z

> Not vantage related. I have an app called fridgedoor that I’ve been building in TS. There is another thread [local-id] where I’ve discussed building an agent, but basically piecing together existing tools.
>
> Ask that thread for a summary

**Assistant update** · `17.2` · 2026-12-31 00:10:22.334Z

> I’ll look up the Fridgedoor thread and ask it to summarize the agent design, decisions, and open questions.

**Assistant** · `17.7` · 2026-12-31 00:11:14.400Z

> I got a detailed handoff from Implementing a Persistent Household Agent (`local-thread:fridgedoor`).
>
> Fridgedoor is a really interesting domain for this exploration because you already have a functioning application, a substantial API, and an MCP server exposing over 100 household operations.
>
> ## The vision
>
> One persistent household agent that:
>
> - Maintains shared household memory and private member-specific memory.
> - Participates in multiple conversations.
> - Executes household operations through MCP.
> - Wakes up on schedules and household events.
> - Requests approval for sensitive operations.
> - Survives crashes and deployments without losing work.
>
> The example workflow from the other thread captures this particularly well:
>
> > Every Sunday afternoon, plan dinners for the coming week, taking into account our calendar and dietary preferences. Ask me to approve the plan before adding groceries.
>
> That single workflow exercises memory, scheduling, MCP, inference, authorization, persistence and resumable execution.
>
> ## What you've already explored
>
> | Technology | Area of interest |
> |---|---|
> | Cloudflare Agents | Durable Objects, scheduling, resumable execution |
> | Pi / Pi Durable | Agent loop, model abstraction, scripted providers |
> | Yielded | Effect-native durable execution and recovery |
> | Mastra | Higher-level agent framework |
> | OpenClaw | Persistent assistant, memory, standing instructions |
> | Nibblets | Custom orchestration, approvals and semantic memory |
>
> You've even experimentally tested crash recovery with Pi Durable and Yielded against real local Fridgedoor MCP operations.
>
> No production agent framework has been selected yet.
>
> ## How this changes my thinking about Blood
>
> I think we have a much more interesting project now.
>
> We could leave the existing TypeScript Fridgedoor application entirely intact and explore building a **persistent household agent from scratch in Blood**.
>
> ```text
> ┌─────────────────────────────────────┐
> │        Fridgedoor Agent (Blood)     │
> │                                     │
> │  Model abstraction                  │
> │  Agent execution loop               │
> │  Conversation management            │
> │  Long-term memory                   │
> │  Durable execution                  │
> │  Scheduling and approvals           │
> │  MCP client                         │
> └──────────────────┬──────────────────┘
>                    │
>               Standard MCP
>                    │
> ┌──────────────────▼──────────────────┐
> │       Existing Fridgedoor (TS)      │
> │                                     │
> │  MCP Server                         │
> │  Effect HTTP API                    │
> │  Household domain                   │
> │  Database                           │
> └─────────────────────────────────────┘
> ```
>
> We could also build a small native Blood MCP server for learning and deterministic experimentation alongside the existing one.
>
> ## What I find particularly compelling
>
> Your TypeScript exploration and this Blood exploration could answer two different questions.
>
> **TypeScript:** How do we compose existing agent infrastructure to deliver a persistent household assistant?
>
> **Blood:** How would we design that infrastructure ourselves using a language with native effects, dependency injection, structured concurrency and explicit capabilities?
>
> We have an existing domain, real requirements, concrete failure scenarios and alternative implementations to learn from.
>
> And we can take our time with it. We don't need to commit to Blood becoming the production implementation of the Fridgedoor agent for this to be a worthwhile project.

## Run 18

**User** · `18.1` · 2026-12-31 00:24:27.682Z

> Yeah we could convert the MCP as well, that would be easy. Basically starting from scratch, how would we go about building this durable agent is what I want to explore

**Assistant** · `18.2` · 2026-12-31 00:24:33.472Z

> I think that's a much more interesting starting point. Let's approach this as if we were designing our own equivalent of Pi Durable, Cloudflare Agents and parts of OpenClaw, using Blood as our implementation language and Fridgedoor as our real-world application.
>
> We can study how those projects solve problems, make our own decisions, and implement the pieces that interest us.
>
> I'd tentatively establish three goals:
>
> - Build a persistent, durable household agent in Blood.
> - Build a native Blood MCP server that interacts with the existing Fridgedoor API.
> - Develop an evaluation infrastructure alongside the agent, leveraging Blood's native DI.
>
> ## The first thing I'd explore is durability itself
>
> What does it actually mean for an agent to be durable?
>
> A conventional agent loop is relatively straightforward.
>
> ```text
> Receive message
>       ↓
> Build context
>       ↓
> Call model ←──────────┐
>       ↓               │
> Tool requested?       │
>       ├── Yes → Execute tool
>       │
>       └── No → Return answer
> ```
>
> We could probably build something like that fairly quickly. The interesting questions emerge when we assume that **the process executing this loop can disappear at any moment**.
>
> - What happens if it disappears during inference?
> - What happens if it disappears after executing a tool?
> - How does it wait three days for someone to approve a meal plan?
> - What happens when another family member sends a message while it's waiting?
> - How does it wake itself up on Sunday morning?
> - What happens when we deploy a new version of the agent?
>
> Those questions should inform the architecture from the beginning.
>
> ## The conceptual pieces
>
> Here's how I'm initially thinking about the domain.
>
> | Concept | Responsibility |
> |---|---|
> | **Agent** | Persistent identity, configuration and behavioral instructions |
> | **Conversation** | A sequence of interactions with one or more household members |
> | **Run** | An individual execution toward an objective |
> | **Step** | An individual model inference, tool execution or other operation |
> | **Memory** | Information retained across conversations |
> | **Trigger** | Something that initiates execution |
> | **Approval** | A decision that suspends execution until resolved |
> | **Tool** | An operation available to the agent through MCP |
>
> These are candidates for our domain model. I'd want us to challenge each of them before settling on anything.
>
> ## The biggest early architectural decision
>
> I see three approaches worth investigating.
>
> ### 1. Persisted agent loop
>
> Write a conventional agent loop and explicitly save its progress after each step.
>
> ```text
> Run
>  ├── Model response       ✓ persisted
>  ├── Tool execution       ✓ persisted
>  ├── Model response       ✓ persisted
>  └── Awaiting approval    ◉ suspended
> ```
>
> On restart, load the run and continue from its last checkpoint.
>
> Relatively straightforward, with recovery logic that we own explicitly.
>
> ### 2. Event-sourced agent
>
> Represent everything that happens as an immutable sequence of events.
>
> ```text
> MessageReceived
> RunStarted
> InferenceRequested
> InferenceCompleted
> ToolCallRequested
> ToolCallCompleted
> ApprovalRequested
> ApprovalGranted
> RunCompleted
> ```
>
> The agent derives its current state from those events.
>
> This is particularly interesting for debugging, observability, replay, branching conversations and evals. It also introduces questions around event versioning, state reconstruction and compaction.
>
> ### 3. Durable execution engine
>
> Build a more general mechanism for executing recoverable operations, similar in concept to Temporal or Cloudflare Workflows.
>
> The agent becomes an application of that execution engine.
>
> Every completed durable operation has its result recorded. When execution recovers, previously completed operations can return their recorded results while unfinished operations require appropriate recovery behavior.
>
> This is probably the most ambitious approach, and potentially the most educational.
>
> These approaches can also be combined.
>
> ## Where Blood becomes particularly interesting
>
> One thing I'd like to investigate is whether we can use Blood's effect system to implement durability through wrapping layers.
>
> Imagine an ordinary agent function that declares its dependencies.
>
> ```blood
> fn run_agent(input: Message) -> Response
>     needs { Model, Tools, Memory, Clock }
> {
>     // Agent logic
> }
> ```
>
> Conceptually, we could provide different implementations of those dependencies.
>
> ```blood
> provide {
>     Model.OpenAI,
>     Model.Durable,
>     Tools.Mcp,
>     Tools.Durable,
>     Memory.SQLite,
>     Clock.Live,
> } {
>     run_agent(input)
> }
> ```
>
> Could `Model.Durable` transparently persist inference results? Could `Tools.Durable` manage execution records and recovery? Could the same agent logic execute against entirely in-memory implementations during tests?
>
> These are illustrative APIs and open research questions. I wouldn't assume Blood's effect system gives us durable execution automatically. We still need to understand operation identity, control flow, state reconstruction and external side effects.
>
> But that's precisely the sort of thing I'd enjoy exploring with this project.
>
> ## How I'd structure our learning
>
> | Exploration | What we build |
> |---|---|
> | 01. Blood fundamentals | A small program exercising services, layers, errors and testing |
> | 02. Durable state | An execution that can stop, restart and resume |
> | 03. Durable effects | A recoverable operation with a recorded result |
> | 04. Model abstraction | A scripted provider and a live provider |
> | 05. MCP | A native Fridgedoor MCP server and client |
> | 06. Agent loop | Multi-turn inference and tool execution |
> | 07. Suspension | Human approvals and resumable runs |
> | 08. Persistent identity | Conversations, household members and memory |
> | 09. Autonomy | Schedules, triggers and proactive behavior |
> | 10. Evaluation | Controlled environments and live model experimentation |
> | 11. Deployment | Cloudflare Durable Objects and native persistence |
>
> We'd introduce tests throughout and revisit the order as we learn.
>
> ## Our first experiment
>
> I'd actually start without an LLM or MCP server.
>
> Take the simplest possible household workflow:
>
> > Add milk to the grocery list, then remind me to pick it up tomorrow.
>
> Simulate both operations. Persist progress. Deliberately kill execution at different points. Restart it. See what happens.
>
> That small experiment exposes many of the fundamental problems of durable execution without introducing the complexity of model inference.
>
> **Before we write any code, though, I'd love to spend some time exploring the different models of durable execution together.** Specifically how Temporal, Cloudflare Workflows, Pi Durable and Yielded approach persistence and recovery, what tradeoffs they've made, and which concepts translate naturally into Blood.
>
> I think that would make an excellent first exploration document for the project, followed by our first architectural decision.

## Run 19

**User** · `19.1` · 2026-12-31 00:59:07.621Z

> For sure. I think let’s have some fun and start a repo in ~/Developer/jer-k.
>
> I think I want to frame this as an agent framework and we’ll build the fridge door agent on top of this. What should we name the repo?

**Assistant update** · `19.2` · 2026-12-31 00:59:15.785Z

> I’ll check what’s already in `~/Developer/jer-k` for naming cues and keep the framework name independent of Fridgedoor.

**Question shown in T3** · 2026-12-31T00:59:38.669Z

> Which name should I use for the local framework repo in ~/Developer/jer-k? My pick is Revenant. The process dies, the agent comes back, and it remembers what it was doing.
>
> Options included revenant, blood-pact, familiar, second-wind

**Assistant** · `19.8` · 2026-12-31 01:00:21.632Z

> My vote is **Revenant**.
>
> A revenant is someone who returns from the dead. A durable agent can lose its process, wake back up, remember what it was doing and continue its work. Plus, there's a nice thematic connection to Blood.
>
> > **Revenant** — A durable agent framework written in Blood.
>
> A few other names I like:
>
> | Name | Rationale |
> |---|---|
> | **Revenant** | Survives process death and resumes execution. |
> | **Blood Pact** | A commitment to eventually completing work. |
> | **Familiar** | A supernatural companion that assists its owner. |
> | **Second Wind** | Recovery and continuation after interruption. |
> | **Lifeblood** | The underlying runtime that keeps agents alive. |
> | **Undying** | A little dramatic, but fun. |
>
> I also considered Marrow, Pulse and Daywalker, but there are already Blood projects using those names.
>
> I particularly like how Revenant would read in code.
>
> ```blood
> revenant.Agent
> revenant.Session
> revenant.Memory
> revenant.Runtime
> revenant.evals
> ```
>
> And eventually:
>
> > Fridgedoor's household assistant is built on Revenant.
>
> I'd go with `~/Developer/jer-k/revenant`. Let's settle on the name together before initializing it.

## Run 20

**User** · `20.1` · 2026-12-31 01:01:17.656Z

> Which name should I use for the local framework repo in ~/Developer/jer-k? My pick is Revenant. The process dies, the agent comes back, and it remembers what it was doing.
> I was thinking something like oil. Agents are robots, blood is to humans as oil is to robots

**Assistant update** · `20.2` · 2026-12-31 01:01:21.746Z

> I like **Oil**. The analogy gives it a reason to be written in Blood, and the name leaves room for the framework to grow beyond crash recovery. I’ll check that `~/Developer/jer-k/oil` is free and use it as the working name for a local repo.

**Assistant** · `20.5` · 2026-12-31 01:01:32.443Z

> **Oil** is a great name. Simple, memorable, and the relationship with Blood makes it fun.
>
> > Blood is to humans as oil is to robots.
>
> I initialized the local repository at ~/Developer/jer-k/oil (`~/Developer/jer-k/oil`) with a minimal [README.md](../../../README.md).
>
> No commits, remote, implementation or architectural decisions yet. Just a starting point for our exploration.
>
> I also like how it'll read in Blood.
>
> ```blood
> oil.Agent
> oil.Session
> oil.Memory
> oil.Runtime
> oil.evals
> ```
>
> *Oil — A durable agent framework written in Blood.*

## Run 21

**User** · `21.1` · 2026-12-31 01:15:41.174Z

> Okay, what I would like to do with the rest of our conversation is create a mission statement, find all the questions we need to answer and write them down, and generally continue and document what we've been doing so that another agent can start working on implementation later on

**Assistant update** · `21.2` · 2026-12-31 01:15:45.850Z

> I’ll use the writing-well skill to turn our conversation into a first draft in Oil. I’ll separate what we’ve agreed on from open questions, so a future agent can see where to start and which decisions still need your input.

**Question shown in T3** · 2026-12-31T01:15:54.398Z

> What should Oil’s mission emphasize? I’ll keep both the learning goal and Fridgedoor in the draft.
>
> Options included Learn how durable agents work by building a framework from scratch in Blood., Build a framework we’d trust to run Fridgedoor, and learn by building it., Explore what Blood’s effect system makes possible for agent runtimes.

**Assistant update** · `21.8` · 2026-12-31 01:16:13.712Z

> Fridgedoor already has a useful recovery case. Its weekly grocery tool returns the original receipt when a retry uses the same request ID and arguments, but changing the order of the selected items causes a conflict. I’ll use that in the notes to show which guarantees Oil can provide and which depend on the tool.

**Assistant update** · `21.12` · 2026-12-31 01:17:54.468Z

> The draft now has 36 open questions, grouped by when we’d need to answer them. I’ve marked the lost-receipt experiment as a proposal and kept the execution model, storage choice, and Cloudflare deployment open. I’ll check the links and make sure the handoff points to the right starting place.

**Assistant** · `21.14` · 2026-12-31 01:18:06.403Z

> I've started putting together the foundation for Oil. I'd like to treat these as living documents that we refine throughout our conversations.
>
> ## Mission statement — first draft
>
> > We're building a durable agent framework from scratch in Blood to learn what it takes for an agent to pick up where it left off. We want to understand what the agent must remember, when it can safely act again, and how to prove that it did the right thing.
>
> ## What's in the repository
>
> | Document | Purpose |
> |---|---|
> | [README.md](../../../README.md) | Mission and project philosophy |
> | [Project notes](../../../docs/project.md) | Our explorations so far, Fridgedoor context and research references |
> | [Open questions](../../../docs/questions.md) | 36 architectural and design questions |
> | [Decision log](../../../docs/decisions.md) | Agreed direction and rationale |
> | [The lost receipt](../../../docs/explorations/lost-receipt.md) | Our first proposed durability experiment |
> | [AGENTS.md](../../../AGENTS.md) | Instructions for future agents working on Oil |
>
> Everything is local and uncommitted. No implementation has started.
>
> ## How I'd like to continue this conversation
>
> We can use this thread as our design room. We'll work through questions together, research existing implementations, challenge assumptions, and continuously update the documentation.
>
> Eventually, an implementation agent should be able to pick up an individual exploration with enough context to understand **what we're building, why we're building it, what we've decided and what remains intentionally undecided.**
>
> ## Let's start with the mission
>
> I think there's one philosophical question worth settling before we get into architecture.
>
> **What would make Oil a successful project for you?**
>
> For example, suppose six months from now we've built a working durable agent framework, learned a tremendous amount about Blood, and ultimately decided to use an existing TypeScript framework for Fridgedoor in production.
>
> Would you consider Oil a complete success?
>
> My instinct from our conversation is yes, but I think the answer deserves to be explicitly reflected in our mission statement.

## Run 22

**User** · `22.1` · 2026-12-31 01:58:27.781Z

> What should Oil’s mission emphasize? I’ll keep both the learning goal and Fridgedoor in the draft.
> Learn how durable agents work by building a framework from scratch in Blood.

**Assistant update** · `22.2` · 2026-12-31 01:58:35.244Z

> I’ll put your wording at the top of the README and record the learning goal in the decision log. Fridgedoor will stay as the application we use to test our ideas.

**Assistant** · `22.6` · 2026-12-31 01:58:56.515Z

> Oil's mission is now officially recorded in the [README](../../../README.md) and [decision log](../../../docs/decisions.md).
>
> > **Learn how durable agents work by building a framework from scratch in Blood.**
>
> That gives us a useful principle for future decisions. When choosing between two approaches, we'll consider which one teaches us more, even if it takes longer to implement.
>
> ## Next discussion — What is a durable agent?
>
> Before getting into implementation details, I'd like us to establish our definition of durability.
>
> When you imagine Oil, which of these capabilities do you consider fundamental?
>
> - **Persistent identity** — An agent exists indefinitely, across process restarts.
> - **Persistent memory** — An agent remembers previous interactions and learned information.
> - **Durable execution** — An interrupted agent can resume unfinished work.
> - **Suspension** — An agent can wait indefinitely for human input or external events.
> - **Autonomy** — An agent can initiate work independently through schedules and triggers.
> - **Concurrency** — An agent can manage multiple simultaneous conversations and objectives.
>
> My instinct is that we'll eventually want all six. The interesting question is which of these belong to the fundamental definition of an agent in Oil, and which should be optional capabilities that developers compose onto it.

## Run 23

**User** · `23.1` · 2026-12-31 02:04:26.492Z

> I think we need to support normal agent behavior, like per thread / conversation and additionally a long lived agent. I think all six of those exist to fill in that

**Assistant update** · `23.2` · 2026-12-31 02:04:30.391Z

> I’ll record both ways to use Oil and all six capabilities. I’ll keep the API design open so we can explore whether a conversation needs its own agent identity or can stand on its own.

**Assistant** · `23.6` · 2026-12-31 02:05:02.245Z

> I think that gives us two distinct ways someone should be able to use Oil.
>
> ## Conversation-scoped agent
>
> The familiar experience you'd get from ChatGPT or Claude.
>
> - Each thread has its own conversation history.
> - The agent responds to messages.
> - It can execute tools and perform multi-step tasks.
> - A conversation can be resumed after a restart.
> - Separate threads can operate independently.
>
> ## Long-lived agent
>
> The experience we're envisioning for Fridgedoor.
>
> - Has an identity independent of any conversation.
> - Can participate in multiple conversations.
> - Maintains long-term memory across conversations.
> - Can initiate work through schedules and events.
> - Has responsibilities that persist beyond individual interactions.
>
> The interesting architectural distinction is that **an agent's lifetime and its execution durability are independent properties.** Even a conversation-scoped agent should be able to recover from interrupted work.
>
> I've recorded this as D04 — Support both single conversations and long-lived agents (`~/Developer/jer-k/oil/docs/decisions.md:25`), along with all six capabilities (`~/Developer/jer-k/oil/docs/project.md:3`).
>
> ## Our next design question
>
> Should these be two fundamentally different types of agents, or should they be the same underlying abstraction with different configurations?
>
> My initial inclination is the latter.
>
> Imagine an agent is simply a definition of behavior, tools, instructions and capabilities. You could instantiate that definition for the lifetime of a conversation or give it a persistent identity that spans many conversations.
>
> That leads to a question I think is worth exploring together.
>
> **In Fridgedoor, when two family members are having separate conversations with the household assistant, are they talking to the same agent or two instances of the same agent that share household memory?**
>
> There are some surprisingly significant implications for concurrency, privacy, persistence and how we model agent identity.

## Run 24

**User** · `24.1` · 2026-12-31 02:06:42.459Z

> So here is my thoughts on this and you should go explore this. But the cloudflare/agents package was undergoing a refactor by matt carey to basically restructure everything as traits. So an implementer of the library could decide what traits their agent has. I think this sounds like the correct approach and would actually fit very well in Blood. Research that

**Assistant update** · `24.2` · 2026-12-31 02:06:44.914Z

> I’ll trace the Cloudflare Agents refactor through the source, PRs, and design notes, then compare how it composes capabilities with Blood’s traits, services, and layers. I’ll record the findings in Oil as research and leave the design decision open.

### Compaction 1

**2026-12-31T02:07:59.113Z** · `24.18` · Codex line 983 · Adjacent input counts 185,342 → 30,109.

[Read the findings](README.md#what-changed-at-each-boundary) · [Inspect the record](compactions.json)

**Assistant update** · `24.19` · 2026-12-31 02:08:01.028Z

> I found Matt Carey’s refactor. Cloudflare calls the pieces *capabilities*. You can install them individually on a plain Durable Object, and the SDK’s `Agent` class bundles several for you. I’m checking how Blood could express the same choices and what Oil would still need to handle after a restart.

**Assistant update** · `24.33` · 2026-12-31 02:09:09.926Z

> Blood’s current guide makes an important distinction. A trait method can decide what should happen, but it can’t declare `needs` to access storage or a clock. I also found a useful Fridgedoor parallel. Cloudflare built a separate approvals capability, then folded it into durable tasks. I’ll document what that suggests for Oil’s six goals.

**Assistant** · `24.42` · 2026-12-31 02:10:16.536Z

> I think you're onto something. Matt Carey's refactor is much further along than I expected, and there's a particularly interesting lesson in how it evolved that applies directly to Oil.
>
> Cloudflare calls these **capabilities**, and they've made them a foundational part of their agent architecture.
>
> ## What Cloudflare built
>
> Historically, Cloudflare's `Agent` class contained practically everything. Scheduling, WebSockets, state, MCP connections, background execution, etc.
>
> By November, three of their primary classes contained over 36,000 lines of code and roughly 1,100 class members. Their [architecture proposal](https://github.com/cloudflare/agents/pull/2934) explains why that became a problem.
>
> Matt's [original refactor](https://github.com/cloudflare/agents/pull/2133) introduced a composable lifecycle.
>
> Today, you can write something like this using their SDK.
>
> ```typescript
> class MyAgent extends DurableObject<Env> {
>   readonly mcp = new MCPClientManager("my-agent", "1.0.0");
>   readonly scheduler = new Scheduler();
>   readonly state = new State({
>     initialState: { count: 0 }
>   });
>
>   readonly lifecycle = Lifecycle.install(this)
>     .use(this.mcp)
>     .use(this.scheduler)
>     .use(this.state);
> }
> ```
>
> Want WebSockets? Install them. Don't need MCP? Leave it out.
>
> Even the agent loop itself is a capability.
>
> Their [current documentation](https://developers.cloudflare.com/agents/runtime/capabilities/) describes the following pieces.
>
> | Capability | Responsibility |
> |---|---|
> | State | Persistent, synchronized state |
> | WebSockets | Client connections |
> | Scheduler | Scheduled and recurring work |
> | MCPClientManager | MCP connections |
> | Sessions | Conversation history |
> | Streams | Persistent, resumable output |
> | Tasks | Durable execution with journaled steps |
> | Queue | Sequential background processing |
> | RoutedAgents | Routing between independent agents |
> | PiHarness | An entire agent loop |
>
> The existing `Agent` class is essentially a preconfigured collection of capabilities, so consumers can still get a batteries-included experience.
>
> ## The really interesting part
>
> There is a shared runtime underneath everything called `Lifecycle`.
>
> It handles:
>
> - Startup and initialization
> - Event dispatch
> - Durable job scheduling
> - Coordination of the Durable Object's single alarm
>
> Each capability owns its own persistence, migrations and recovery behavior where needed. It implements whichever lifecycle hooks it requires.
>
> Cloudflare also allows capabilities to compose other capabilities. For example, [ThinkHarness](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/harness.ts#L1629-L1635) can receive an existing Tasks implementation or construct its own.
>
> **This means the framework itself can be built out of the same primitives that application developers use.**
>
> That's a property I'd love for Oil to have.
>
> ## How this translates to Blood
>
> There's an interesting wrinkle here. Blood actually gives us multiple language constructs to express this architecture.
>
> According to [Blood's effects guide](https://github.com/anomalyco/blood/blob/acd59bd8727ede957f869a45066927f810c8feb5/docs/guide/effects.md#L11-L47), traits are strictly pure. A trait method cannot declare `needs` to access external services.
>
> That suggests a division of responsibilities.
>
> | Blood construct | Potential role in Oil |
> |---|---|
> | `trait` | Behavioral contracts and policies |
> | `service` | Operations an agent can perform |
> | `layer` | Implementations of those operations |
> | `needs` | Explicit dependencies of a behavior |
> | `provide` | Composition of an application |
> | Oil's runtime | Lifecycle, dispatch, persistence and recovery |
>
> Imagine these hypothetical Blood function signatures.
>
> ```blood
> fn chat(message: Message) -> Response
>     needs { Model, Sessions }
>
> fn plan_dinners(request: Request) -> Proposal
>     needs { Model, Tools, Tasks }
>
> fn schedule_weekly_dinners(request: Request)
>     needs { Scheduler }
> ```
>
> And then hypothetical composite layers.
>
> ```blood
> layer ChatAgent = {
>     Model.Live,
>     Sessions.Persistent
> }
>
> layer HouseholdAgent = {
>     Model.Live,
>     Sessions.Persistent,
>     Tools.MCP,
>     Tasks.Durable,
>     Scheduler.Persistent
> }
> ```
>
> For an eval, we could assemble a different set.
>
> ```blood
> layer HouseholdAgentEval = {
>     Model.Scripted,
>     Sessions.InMemory,
>     Tools.Fixtures,
>     Tasks.InMemory,
>     Scheduler.Simulated
> }
> ```
>
> These are illustrative API sketches, which I haven't compiled.
>
> The compelling part is that **the same mechanism we use to compose an agent could also be the mechanism we use to evaluate it.**
>
> That brings us right back to where our original conversation started with dependency injection.
>
> ## One lesson worth stealing from Matt
>
> I found two particularly relevant PRs.
>
> - **November 22** — Matt [introduces an Approvals capability](https://github.com/cloudflare/agents/pull/2937) that lets work pause for a human decision and recover after a restart.
> - **November 23** — Matt [deletes the Approvals capability](https://github.com/cloudflare/agents/pull/3045) and moves its functionality onto Tasks.
>
> Why? Approvals had become a second durable execution engine, maintaining its own tables, jobs and recovery mechanisms.
>
> A pending approval could simply be represented as a suspended task.
>
> That's incredibly relevant to the six capabilities we discussed earlier.
>
> | Our design goal | Potential underlying primitive |
> |---|---|
> | Persistent identity | Identity |
> | Persistent memory | Memory |
> | Durable execution | Tasks |
> | Suspension | Tasks |
> | Autonomy | Scheduler + Tasks |
> | Concurrency | Tasks + execution policy |
>
> We might want all six behaviors while needing considerably fewer underlying abstractions.
>
> ## What I would explore for Oil
>
> I'd like to explore whether we can build Oil around a small runtime with independently composable capabilities, and eventually offer convenient combinations.
>
> For example:
>
> | | Chat agent | Durable assistant | Fridgedoor |
> |---|:---:|:---:|:---:|
> | Model | ✓ | ✓ | ✓ |
> | Conversations | ✓ | ✓ | ✓ |
> | Tools | ✓ | ✓ | ✓ |
> | Durable execution | | ✓ | ✓ |
> | Human approval | | ✓ | ✓ |
> | Long-term memory | | | ✓ |
> | Scheduling | | | ✓ |
> | Persistent agent identity | | | ✓ |
>
> These are possible configurations. An application could choose its own combination.
>
> I've documented the research in [002 — Composable Agents](../../../docs/explorations/composable-agents.md) and added three [open questions](../../../docs/questions.md#composing-an-agent). I've left the architectural decision open.
>
> ---
>
> The next question I'd like to explore with you is **whether an agent should itself be a capability.**
>
> Cloudflare effectively went down that road by making the agent harness installable.
>
> That would mean Oil's foundation could be a durable execution runtime. An LLM-powered agent would be one of the things you can compose on top of it.
>
> You could even have a completely deterministic workflow that incorporates an agent for just one step, while sharing the same durability, scheduling and recovery primitives.
>
> I find that direction particularly compelling for Fridgedoor.

## Run 25

**User** · `25.1` · 2026-12-31 02:10:51.026Z

> After this decision, I think we should change direction and work bottom up, not top down

**Assistant update** · `25.2` · 2026-12-31 02:10:54.344Z

> I’ll record the shift to bottom-up exploration and keep the agent-loop decision open. I’ll also update the handoff so the next step after that decision starts with a concrete failure we can reproduce.

**Assistant** · `25.5` · 2026-12-31 02:11:17.443Z

> I agree. We've explored enough of the architecture to have a direction. Continuing top-down risks designing abstractions before we understand the problems they solve.
>
> I've recorded [D05 — Work from the bottom up](../../../docs/decisions.md#d05--work-from-the-bottom-up).
>
> Once we settle this last architectural question, we'll start with small Blood experiments, understand their behavior, and let the framework emerge from what we learn.
>
> **So, one final top-down decision.**
>
> Should Oil fundamentally be:
>
> - **A durable execution framework** where an agent loop is an optional capability.
> - **A durable agent framework** where the agent loop is central and other capabilities extend it.
>
> I'm leaning toward the first. It gives us room to explore durability independently of LLMs, while Fridgedoor keeps us grounded in why we're building it.

## Run 26

**User** · `26.1` · 2026-12-31 02:13:30.772Z

> Hmm, is there isn't an agent loop, then what is it?

**Assistant** · `26.2` · 2026-12-31 02:13:36.798Z

> Without an agent loop, it's essentially a **durable workflow engine**. Think Temporal or Cloudflare Workflows.
>
> Consider two ways of implementing the same Fridgedoor feature.
>
> ### A durable workflow
>
> The developer explicitly defines what happens.
>
> 1. Wake up Sunday afternoon.
> 2. Fetch the household calendar.
> 3. Ask an LLM to generate a meal plan.
> 4. Suspend execution until a parent approves.
> 5. Add groceries to the shopping list.
> 6. Notify the household.
>
> There is an LLM involved, but the developer controls the execution path.
>
> ### A durable agent
>
> The developer provides instructions, tools and constraints.
>
> > Plan dinners for the upcoming week. Respect everyone's schedules and dietary preferences. Obtain approval before purchasing anything.
>
> The agent loop determines what happens next. It might check the calendar, inspect previous meals, discover someone is traveling, ask a clarifying question, and adjust its plan.
>
> The model controls the execution path within the boundaries the developer establishes.
>
> ### Where they overlap
>
> Both need persistence, retries, suspension, scheduling and recovery. The interesting question is whether those primitives should exist independently of the agent loop.
>
> And thinking about your question, I'd refine my earlier recommendation.
>
> **Oil can be a durable agent framework whose underlying durability primitives work independently of an agent loop.**
>
> We don't necessarily need to build a general-purpose workflow engine or expose one as a product. We can build those primitives from the bottom up, with the explicit intention of supporting agents.
>
> That's a meaningful distinction in scope. We're still building Oil because we want to learn how durable agents work.

## Run 27

**User** · `27.1` · 2026-12-31 02:21:45.401Z

> I’ve never quite understood the agent as workflows approach. I think our base primitive is the agent loop. Think of pi and pi durable.
>
> Here’s a thought for our bottom up approach. Make a markdown file that has a list of the things we decide on from bottom up like
>
> Agent
>   …
>     Agent loop
>
> The agent loop portion will link to a decision file

**Assistant update** · `27.2` · 2026-12-31 02:21:48.932Z

> I’ll record the agent loop as Oil’s base primitive and create a Markdown map that grows as we make decisions. I’ll leave the space between the loop and the agent open.

**Assistant** · `27.5` · 2026-12-31 02:22:21.481Z

> Created [architecture.md](../../../docs/architecture.md). It currently looks like this:
>
> - Agent
>   - …
>     - [Agent loop](../../../docs/decisions/agent-loop.md)
>
> Each piece will link to its own decision file explaining what we chose, why, the alternatives we considered, and what remains open.
>
> I've recorded **D06 — The agent loop is Oil’s base primitive**, with Pi and Pi Durable as reference points.
>
> We'll fill in the hierarchy from the bottom up as we learn. No speculative layers.

## Run 28

**User** · `28.1` · 2026-12-31 02:22:44.326Z

> Don’t make the files numbered

**Assistant update** · `28.2` · 2026-12-31 02:22:46.374Z

> I’ll remove the numeric prefixes from the decision and exploration filenames, update the links, and keep the decision and question IDs inside the documents.

**Assistant** · `28.5` · 2026-12-31 02:23:00.508Z

> Renamed all three files and updated their links.
>
> - [agent-loop.md](../../../docs/decisions/agent-loop.md)
> - [composable-agents.md](../../../docs/explorations/composable-agents.md)
> - [lost-receipt.md](../../../docs/explorations/lost-receipt.md)
>
> Future files will use descriptive names without numeric prefixes.

## Run 29

**User** · `29.1` · 2026-12-31 02:24:57.570Z

> Okay so in our agent loop file, and all the files after. We should reference things we explore. For example in my agent at work we use the ai SDK but now Cloudflare suggests using its pi runtime instead of the ai SDK.
>
> We need to see what is available here in blood or if we’re building from scratch

**Assistant update** · `29.2` · 2026-12-31 02:24:59.307Z

> I’ll check what Cloudflare recommends for Pi and the AI SDK, then look for agent loops, model clients, and tool support in Blood. I’ll add the sources and what they tell us to the agent-loop decision, along with a convention for future notes.

**Assistant update** · `29.13` · 2026-12-31 02:25:54.476Z

> Cloudflare recommends Pi for most new agents and still supports the AI SDK. I also found a Pi-inspired toolkit written in Blood, plus a few other community projects. I’ll check their source for the key question for Oil — can we reuse a model client while keeping control of the loop?

**Assistant update** · `29.30` · 2026-12-31 02:27:17.216Z

> I found a concrete example of the split we’re considering. `bloody-agents` uses Type O for model calls and keeps its own loop. Its code also shows where a crash can leave a grocery write uncertain. I’ll link that example alongside two Blood implementations that handle the next step differently.

**Assistant** · `29.33` · 2026-12-31 02:28:20.166Z

> There's actually a pretty interesting ecosystem emerging in Blood already.
>
> **We have options for both building and borrowing.**
>
> ## Cloudflare, Pi and the AI SDK
>
> You remembered correctly. [Cloudflare's harness documentation](https://developers.cloudflare.com/agents/harnesses/) explicitly recommends Pi for most new agents. They still support the AI SDK through Think and their model integrations.
>
> The distinction that's interesting for Oil is which component owns the agent loop, conversation history and recovery.
>
> ## What's available in Blood
>
> I found no first-party agent framework or model SDK in Blood's [package catalog](https://github.com/anomalyco/blood/tree/dev/pkg), but there are several community projects worth exploring.
>
> | Project | What it provides |
> |---|---|
> | [agent-toolkit](https://github.com/daemtri/agent-toolkit) | Pi-inspired agent framework using Blood's native DI, scripted models, tools and deterministic evals. |
> | [Type O](https://github.com/oorestisime/type-o) | Multi-provider AI SDK with streaming, typed tools and fake models. |
> | [aiconnect.blood](https://github.com/calionauta/aiconnect.blood) | Multi-provider model SDK with streaming, tool calling and injectable test responses. |
> | [pi-blood](https://github.com/arhen/pi-blood) | A community port of Pi's coding agent. |
> | [bloody-agents](https://github.com/hlix-ai/bloody-agents) | Durable agents, replay logs and human approvals built on Type O. |
> | [nanocode-blood](https://github.com/nanocodexyz/nanocode-blood) | Durable agent runtime with native and WASM targets, including a Cloudflare deployment example. |
> | [Hemo](https://github.com/HendryAvila/hemo) | Pi Durable-inspired agent with a state machine that separates decisions from execution. |
>
> **[agent-toolkit](https://github.com/daemtri/agent-toolkit) is particularly fascinating.** Somebody independently arrived at many of the ideas that started our conversation, including using Blood's dependency injection for deterministic agent evaluations.
>
> ## My recommendation for Oil
>
> Given our learning objective, my initial preference would be:
>
> | Component | Approach |
> |---|---|
> | Agent loop | Build ourselves |
> | Model provider abstraction | Explore existing libraries |
> | Provider-specific HTTP and streaming | Reuse where possible |
> | MCP protocol | Blood's first-party packages |
> | Durability and recovery | Explore and build ourselves |
>
> We haven't committed to any of these libraries. I've reviewed their source and tests, but haven't compiled them.
>
> ## Documentation
>
> I've expanded [agent-loop.md](../../../docs/decisions/agent-loop.md) with a **What we explored** section containing 23 external references, including links to specific implementations and tests.
>
> I've also updated [AGENTS.md](../../../AGENTS.md) so future decisions and explorations follow the same convention.
>
> ---
>
> I think our next exploration should be **how an agent loop actually works internally**. I'd like to walk through Pi's implementation alongside agent-toolkit and Hemo. They give us two particularly interesting approaches to compare in Blood, and that comparison should inform what we build first.

## Run 30

**User** · `30.1` · 2026-12-31 02:29:22.360Z

> Pi itself can use an OpenAI subscription. It would be great while building this if we could do the same. I know it’s more restrictive for production, but for localhost can we make sure we can use a sub?
>
> Since this isn’t meant to be fully general purpose we could shortcut a full ai harness and only work with OpenAI for now. But make it a pluggable architecture so we can swap it out later.

**Assistant update** · `30.2` · 2026-12-31 02:29:27.260Z

> I’ll check how Pi uses a ChatGPT subscription, what OpenAI supports for local development, and whether Oil can use that path while keeping the agent loop in Blood. I’ll record the provider decision and any limits I find.

**Assistant update** · `30.4` · 2026-12-31 02:29:33.272Z

> I’m using the OpenAI docs skill to verify the supported sign-in options. Your local Codex CLI already reports that it’s signed in with ChatGPT. I’ll check whether that gives Oil access to individual model turns or only to a full Codex session.

**Assistant update** · `30.22` · 2026-12-31 02:30:35.644Z

> OpenAI explicitly supports personal projects running locally through Sign in with ChatGPT. Oil can request individual model responses under an eligible plan and keep control of the loop. I also found a restriction that affects our design. The subscription route supports local function calls, but it doesn’t support OpenAI-hosted MCP connections.

**Assistant** · `30.26` · 2026-12-31 02:31:37.496Z

> **Yes! OpenAI officially supports this use case.** Their [Sign in with ChatGPT documentation](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt) explicitly includes personal projects running locally.
>
> We can use an eligible ChatGPT subscription to make Responses API requests without a separately billed API key.
>
> Interestingly, [Pi supports two different subscription integrations](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/coding-agent/docs/subscriptions.md#L45-L52). The direct OpenAI integration is the one I'd explore for Oil.
>
> ### How I'd approach it
>
> We define a small `Model` service in Blood, hypothetically something like:
>
> ```blood
> pub service Model {
>     fn generate(request: ModelRequest)
>         -> ModelResponse
>         fails { ModelError };
> }
> ```
>
> Then we provide interchangeable implementations.
>
> | Layer | Purpose |
> |---|---|
> | `Model.OpenAI` | Live inference using our ChatGPT subscription |
> | `Model.Scripted` | Deterministic tests and evals |
> | `Model.Anthropic` | Potential future provider |
>
> The agent loop only knows about `Model`.
>
> ### Some interesting constraints
>
> OpenAI's [subscription API restrictions](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations) actually align quite well with our learning goals.
>
> - Streaming is required.
> - Server-side conversation storage is disabled.
> - We must supply conversation history ourselves.
> - Function calling is supported with specific formatting requirements.
> - MCP execution would happen on our side.
>
> We'll also need to implement OAuth sign-in. Fortunately, [pi-blood already has a Blood implementation](https://github.com/arhen/pi-blood/blob/d26a65e53b2718af756b73a2cbfd6d3f0983b85b/src/chatgpt.blood) we can study.
>
> I've verified the documented integration path. We still need a live test to confirm your account's eligibility and the complete tool-calling flow.
>
> ### Documentation
>
> Recorded in [model-provider.md](../../../docs/decisions/model-provider.md) and updated our [architecture map](../../../docs/architecture.md).
>
> - Agent
>   - …
>     - [Agent loop](../../../docs/decisions/agent-loop.md)
>       - [Model provider](../../../docs/decisions/model-provider.md) — OpenAI first
>
> I think this is a good simplification. We can learn how a single provider works in depth and let Blood's DI give us extensibility when we need it.

## Run 31

**User** · `31.1` · 2026-12-31 02:46:41.876Z

> Perfect. I would just add a note that our model layer needs to be totally swappable. Like if someone made an AI SDK or something that worked for all providers and someone wanted to use oil in production, we could swap.

**Assistant update** · `31.2` · 2026-12-31 02:46:45.346Z

> I’ll add a note that the entire model client can be replaced, including by a multi-provider SDK, without changing Oil’s agent loop or tools.

**Assistant** · `31.5` · 2026-12-31 02:46:54.404Z

> Added to [model-provider.md](../../../docs/decisions/model-provider.md).
>
> **The entire model layer must be replaceable.** A future multi-provider SDK should be able to replace our OpenAI implementation without changing the agent loop or tool handlers. All SDK-specific types, authentication and transport details stay inside the implementation.

## Run 32

**User** · `32.1` · 2026-12-31 02:49:00.054Z

> Okay so the next part is probably actually lower but the storage layer

**Assistant update** · `32.2` · 2026-12-31 02:49:05.070Z

> I’ll look at what Pi Durable actually saves and how Blood’s storage options work. I’ll use the soccer lookup and lost grocery receipt to show where storage fits relative to the loop and model provider.

**Assistant update** · `32.15` · 2026-12-31 02:50:02.241Z

> Pi Durable separates conversation entries from work in progress, then lets the runtime save both in one commit. Blood’s SQLite package gives us an easy way to explore that with the same queries in memory and on disk. I’ll document the tradeoff and leave the storage choice open.

**Assistant** · `32.18` · 2026-12-31 02:50:47.845Z

> I think storage sits alongside the model provider, underneath the agent loop. Both are dependencies the loop consumes.
>
> Our emerging architecture would look something like this.
>
> - Agent
>   - …
>     - Agent loop
>       - Model provider
>       - Storage
>
> ## How Pi approaches storage
>
> There's an interesting distinction between Pi and Pi Durable.
>
> **[Pi](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/coding-agent/docs/session-format.md)** stores conversations as JSONL files. Each entry has an ID and parent ID, allowing conversations to branch.
>
> **[Pi Durable](https://github.com/earendil-works/pi/tree/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/storage)** defines a storage interface with interchangeable implementations.
>
> - In-memory
> - SQLite
> - JSONL
> - IndexedDB
> - Cloudflare Durable Objects
>
> It also distinguishes between conversation history and execution state, allowing both to be committed atomically.
>
> ## What Blood already gives us
>
> Blood has surprisingly good first-party support here.
>
> | Package | Purpose |
> |---|---|
> | [sql](https://github.com/anomalyco/blood/tree/dev/pkg/sql) | Database abstraction using services and layers |
> | [sql.sqlite](https://github.com/anomalyco/blood/tree/dev/pkg/sql/sqlite) | In-memory and file-backed SQLite |
> | [bsqlite](https://github.com/anomalyco/blood/tree/dev/pkg/bsqlite) | SQLite engine written in Blood |
> | [sql.pg](https://github.com/anomalyco/blood/tree/dev/pkg/sql/pg) | PostgreSQL adapter |
> | [kv](https://github.com/anomalyco/blood/tree/dev/pkg/kv) | Native key-value storage engine |
>
> ## What I'd propose for Oil
>
> Similar to our model provider decision, I'd want storage to be completely swappable.
>
> Hypothetically, our implementations could be:
>
> - `Storage.Memory` — tests and evals
> - `Storage.SQLite` — local development
> - `Storage.DurableObject` — Cloudflare
> - `Storage.Postgres` — traditional server deployments
>
> We could start with just SQLite and in-memory storage.
>
> But there's a more fundamental question I think we should answer first.
>
> **What exactly are we storing?**
>
> I see three distinct concerns.
>
> | Concern | Example |
> |---|---|
> | Conversation history | What did the user, model and tools say? |
> | Execution state | What was the agent doing when it died? |
> | Long-term memory | What has the agent learned about this household? |
>
> My instinct is that the first two belong together because of their transactional relationship. Long-term memory could be an entirely separate abstraction that we explore later.
>
> I've recorded the research in [storage.md](../../../docs/explorations/storage.md), leaving the decision open.
>
> Would you agree that we should define storage as a swappable abstraction responsible for conversation history and execution state, and defer memory?

## Run 33

**User** · `33.1` · 2026-12-31 02:54:39.795Z

> Yea memory is a trait / capability and slightly separate. I agree with what you said about the swapping. I think it also needs to be an array, what if someone wants to store locally in SQLite and export to Postgres for analysis

**Assistant update** · `33.2` · 2026-12-31 02:54:43.160Z

> I’ll record memory as a separate capability and storage as replaceable and composable. I’ll use the SQLite-to-Postgres example to spell out which store Oil resumes from and what happens if the export fails.

**Assistant** · `33.8` · 2026-12-31 02:55:27.020Z

> I like that. I'd give each destination in the array a role.
>
> Something conceptually like:
>
> ```text
> storage = [
>     Primary(SQLite),
>     Export(Postgres),
>     Export(S3)
> ]
> ```
>
> The primary store is responsible for persistence and recovery. Exporters receive committed data independently.
>
> That opens up some interesting possibilities.
>
> | Destination | Purpose |
> |---|---|
> | SQLite | Local execution and recovery |
> | PostgreSQL | Analytics across agents |
> | S3 | Historical archival |
> | In-memory | Testing and evals |
>
> I'd also allow exporters to select which data they receive. Someone might want tool usage statistics without exporting entire conversations.
>
> The important question is **what happens when PostgreSQL is unavailable?**
>
> My preference would be to continue executing locally and let PostgreSQL catch up later. The [transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) is worth exploring here.
>
> I've recorded [D08 — Storage](../../../docs/decisions/storage.md) and updated the [architecture map](../../../docs/architecture.md).
>
> - Agent
>   - Long-term memory (optional capability)
>   - …
>     - Agent loop
>       - Model provider
>       - Storage
>
> Multiple destinations and swappability are agreed. The distinction between primary storage and exporters is still a proposal.

## Run 34

**User** · `34.1` · 2026-12-31 03:00:00.574Z

> Yea I think that makes sense. One primary and an array of exporters. Add a note about the transactional outbox pattern for me to pick back up with another agent. I'm not familiar with it, but I can research later

**Assistant update** · `34.2` · 2026-12-31 03:00:04.277Z

> I’ll update D08 to show one primary store and a separate array of exporters. I’ll also leave a short outbox research note with the SQLite-to-Postgres failure case so another agent can pick it up later.

**Assistant** · `34.5` · 2026-12-31 03:00:37.902Z

> Updated [D08 — Storage](../../../docs/decisions/storage.md) to establish one primary store and an array of zero or more exporters.
>
> ```text
> storage = {
>   primary: SQLite,
>   exporters: [Postgres]
> }
> ```
>
> Created [transactional-outbox.md](../../../docs/explorations/transactional-outbox.md) with a beginner-friendly introduction, failure scenarios, references and questions to explore with a future agent.
>
> The delivery mechanism remains undecided.

## Run 35

**User** · `35.1` · 2026-12-31 03:05:02.912Z

> Okay what else exists at this layer?

**Assistant update** · `35.2` · 2026-12-31 03:05:07.776Z

> I’ll compare Oil’s current map with Pi and a Blood-native loop, then separate the pieces a single turn needs from capabilities we can explore later.

**Assistant** · `35.8` · 2026-12-31 03:05:49.563Z

> Looking at [Pi's agent loop](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts) and [agent-toolkit's Blood services](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood), I see four more candidates at this layer.
>
> | Component | Responsibility | Status |
> |---|---|---|
> | Model provider | Communicate with the LLM | Decided |
> | Storage | Persist conversations and execution state | Decided |
> | **Tools** | Discover, validate and execute tools | Open |
> | **Context** | Assemble what the model sees each turn | Open |
> | **Events** | Communicate what's happening inside the loop | Open |
> | **Run control** | Cancellation, steering, limits and termination | Open |
>
> ### Tools
>
> I'd expect multiple implementations here.
>
> - Native Blood functions
> - MCP tools
> - Scripted tools for evals
>
> The agent loop shouldn't care where a tool comes from.
>
> ### Context
>
> This one is particularly interesting because it sits between storage and the model provider.
>
> Storage might contain 500 messages. Something needs to decide which messages, system instructions, tool definitions and summaries are included in the next model request.
>
> This is also where a future memory capability could contribute information.
>
> ### Events
>
> Things like:
>
> - `agent_started`
> - `turn_started`
> - `message_delta`
> - `tool_execution_started`
> - `tool_execution_completed`
> - `turn_completed`
> - `agent_completed`
>
> A UI could subscribe to these. An eval harness could record them. An observability integration could trace them.
>
> ### Run control
>
> This encompasses some of my favorite behaviors in Pi.
>
> - **Steering** — injecting a correction while the agent is working.
> - **Follow-ups** — queuing another request for when the agent finishes.
> - **Cancellation** — interrupting an active run.
> - **Limits** — bounding model calls, execution time and cost.
>
> ---
>
> There are also lower-level dependencies like clocks, ID generation and concurrency primitives that I'd initially lean on Blood's standard library to provide.
>
> I've documented these candidates in [agent-loop.md](../../../docs/decisions/agent-loop.md) without adding them to our agreed architecture yet.
>
> **I'd explore tools next.** There's an interesting architectural question there about whether MCP is itself a first-class primitive of Oil or simply one implementation of a more general tool provider.

## Run 36

**User** · `36.1` · 2026-12-31 03:35:16.831Z

> Okay tools are pretty straight forward. They can be any of the three you mentioned. They’re passed in from the out layers

**Assistant update** · `36.2` · 2026-12-31 03:35:20.637Z

> I’ll record tools as inputs supplied by the outer layers. The loop can use a native Blood function, an MCP tool, or a scripted fixture through the same interface.

**Assistant** · `36.5` · 2026-12-31 03:35:47.123Z

> Recorded in [D09 — Tools](../../../docs/decisions/tools.md).
>
> Outer layers supply tools to the agent loop. They can be native Blood functions, MCP tools or scripted fixtures. The loop remains agnostic to their implementation.
>
> Our [architecture](../../../docs/architecture.md) now looks like this.
>
> - Agent
>   - Long-term memory (optional capability)
>   - …
>     - Agent loop
>       - Model provider
>       - Storage
>       - Tools
>
> **Next up is context.** I think this one deserves more exploration, particularly how system prompts, conversation history, context windows, compaction and eventually memory interact.

## Run 37

**User** · `37.1` · 2026-12-31 03:37:34.416Z

> Oh that made me think of something. Permissions. Read only, ask for access, full access etc

**Assistant update** · `37.2` · 2026-12-31 03:37:36.319Z

> I’ll trace where Pi and the Blood toolkit check permissions, then use a Fridgedoor example to separate what the agent may do from what the person using it is allowed to do.

**Assistant** · `37.11` · 2026-12-31 03:38:25.701Z

> Oh, permissions are particularly interesting because they intersect tools, durability and autonomy.
>
> I'd consider making **permissions another pluggable dependency of the agent loop**, supplied by the outer layers just like tools.
>
> ## Permission modes
>
> Oil could provide some sensible defaults.
>
> | Mode | Read operations | Write operations |
> |---|---|---|
> | Read only | Allow | Deny |
> | Ask before changes | Allow | Ask |
> | Full access | Allow | Allow |
> | Custom | Application-defined | Application-defined |
>
> Underneath, every tool invocation would go through a permission policy that returns one of three decisions.
>
> ```blood
> enum PermissionDecision {
>     Allow,
>     Deny,
>     Ask,
> }
> ```
>
> This is an illustrative Blood sketch.
>
> ## Where it gets interesting
>
> Imagine Fridgedoor supplies a custom permission policy.
>
> | Tool | Decision |
> |---|---|
> | Read calendar | Allow |
> | List groceries | Allow |
> | Add groceries | Allow |
> | Delete groceries | Ask |
> | Delete household | Deny |
>
> Full access would still respect the requesting user's underlying application permissions.
>
> ### Ask becomes a durability problem
>
> Imagine the agent is running autonomously on Sunday afternoon.
>
> 1. The agent decides to update the meal plan.
> 2. The permission policy returns `Ask`.
> 3. Oil persists the pending tool call.
> 4. The agent suspends.
> 5. A parent approves on Tuesday.
> 6. Oil resumes execution after rechecking permissions.
>
> This gives us a very concrete reason to build durable suspension into the framework.
>
> ## How others approach this
>
> [Pi has a `beforeToolCall` hook](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/types.ts#L318-L326) that can prevent execution. The Blood [agent-toolkit already demonstrates pausing and resuming tool calls](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/approval_tests.blood#L78-L156) through injectable hooks.
>
> One wrinkle is that MCP's `readOnlyHint` is advisory, according to the [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25/schema#toolannotations). We'll need to consider how much we trust tool declarations.
>
> I've documented this in [permissions.md](../../../docs/explorations/permissions.md).
>
> **My initial preference would be to make permissions a first-class, swappable policy, with read-only, ask and full access as built-in implementations.** That gives application developers the freedom to implement entirely custom authorization behavior.

## Run 38

**User** · `38.1` · 2026-12-31 03:42:23.723Z

> Yes, maybe it’s all one layer. Or two layers. Like what the agent can do vs RBAC. For example the agent has full access, but the child is not allowed to delete chores

**Assistant update** · `38.2` · 2026-12-31 03:42:27.905Z

> I’ll use the child deleting a chore to separate the two decisions and document where each should be enforced, while leaving the number of Blood layers open.

**Assistant** · `38.6` · 2026-12-31 03:43:00.560Z

> I think these are **two distinct policies with one enforcement point** in the agent loop.
>
> ### 1. Application authorization (RBAC)
>
> What is the person allowed to do? The application determines this.
>
> ### 2. Agent permissions
>
> What is the agent allowed to do on that person's behalf? Oil provides this mechanism.
>
> The most restrictive decision wins.
>
> | User | Agent mode | Delete chore |
> |---|---|---|
> | Child | Full access | Deny |
> | Child | Ask | Deny |
> | Parent | Read only | Deny |
> | Parent | Ask | Request confirmation |
> | Parent | Full access | Allow |
>
> An important distinction here is that **asking for confirmation cannot elevate someone's privileges.** A child asking a parent to authorize a deletion would be a separate delegation or approval mechanism.
>
> I'd lean toward two independently injectable Blood services that Oil evaluates together. That would let Fridgedoor bring its own authorization implementation while using Oil's built-in permission modes.
>
> There's also an interesting implication for long-lived agents. If a parent schedules something on Sunday and loses permission on Monday, whose authority does the agent operate under on Tuesday?
>
> I've recorded [D10 — Permissions](../../../docs/decisions/permissions.md) with the agreed authority boundary, leaving the exact layer composition open.

## Run 39

**User** · `39.1` · 2026-12-31 03:44:32.003Z

> Yea I think two layers makes sense. Let’s move on to context

**Assistant update** · `39.2` · 2026-12-31 03:44:33.858Z

> I’ll record the two permission layers, then compare how Pi, Pi Durable, and Blood’s agent-toolkit decide what the model sees on each turn.

### Compaction 2

**2026-12-31T03:45:31.092Z** · `39.10` · Codex line 1823 · Adjacent input counts 179,860 → 26,624.

[Read the findings](README.md#what-changed-at-each-boundary) · [Inspect the record](compactions.json)

**Assistant** · `39.13` · 2026-12-31 03:45:40.638Z

> Recorded the [two permission layers](../../../docs/decisions/permissions.md).
>
> ## Context
>
> I think there are three distinct concepts here.
>
> | Component | Responsibility |
> |---|---|
> | Storage | What has happened |
> | Context | What the model needs to see right now |
> | Memory | What the agent has learned over time |
>
> Context gets assembled **before every model call**, potentially multiple times within a single user interaction.
>
> Imagine asking Fridgedoor, “What can we make for dinner before soccer?”
>
> The first model call might receive:
>
> - System instructions
> - Current date and time
> - Household dietary preferences
> - Conversation history
> - Available tools
>
> The model calls `get_calendar_events`. The next model call receives that same context plus the tool call and its result.
>
> ## What others do
>
> - [Pi](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L397-L411) exposes `transformContext` and `convertToLlm` hooks.
> - [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L717-L730) supports compaction, summarizing older conversation history while retaining the original entries in storage.
> - [Blood's community agent-toolkit](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/context_policy.blood) already implements an injectable `ContextPolicy` service.
>
> ## What I'm thinking for Oil
>
> I'd lean toward a replaceable **context builder** with a sensible default and an array of context contributors supplied by the outer layers.
>
> ```text
> Context Builder
>   ├── System instructions
>   ├── Conversation history
>   ├── Available tools
>   ├── Context contributors[]
>   │     ├── Current date and time
>   │     ├── Household information
>   │     └── Relevant memories
>   └── Context window management
> ```
>
> This would also be particularly nice for evals. We could inject a fixed date, synthetic household information and deterministic memories, then inspect exactly what the model received.
>
> I've documented the [context exploration](../../../docs/explorations/context.md) with the references.
>
> **The first decision I'd make is whether context contributors should only be additive, or whether they should also be able to transform the existing context.**
>
> For example, should a contributor be able to remove an irrelevant tool result, redact information or summarize previous messages? Or should that be a separate responsibility owned by the context builder?

## Run 40

**User** · `40.1` · 2026-12-31 03:47:57.335Z

> I think this is going to be a huge question to solve. I think we should leave notes behind to investigate openclaw, pi-durable, and even the codex CLI. Compaction works great with you, there may be something to clean.
>
> What other questions did you have? Can you list and record them all

**Assistant update** · `40.2` · 2026-12-31 03:48:00.082Z

> I’ll turn the context discussion into a research backlog, with specific things to investigate in OpenClaw, Pi Durable, and the Codex CLI. I’ll keep the design choices open and check the existing questions for overlap.

**Assistant update** · `40.14` · 2026-12-31 03:48:52.819Z

> I found three useful angles for the research notes. OpenClaw separates temporary pruning from saved summaries, Pi Durable tests what happens when new input arrives during compaction, and Codex checks what the model sees after a restart or fork. I’ll use those examples to make the open questions concrete.

**Assistant update** · `40.17` · 2026-12-31 03:49:47.083Z

> I’ve recorded 20 context questions, including the three we already had. I also added a Fridgedoor scenario for comparing all three systems. A parent corrects the schedule during compaction, then the agent restarts before grocery approval. I’ll check the links and question IDs now.

**Assistant** · `40.19` · 2026-12-31 03:49:58.282Z

> I agree. Context management could easily become an entire project of its own. Let's leave it open for a dedicated exploration.
>
> I've recorded [20 context questions](../../../docs/questions.md#context-and-compaction) and a [research plan](../../../docs/explorations/context.md#research-to-pick-up-later) covering three implementations.
>
> | Project | What we should investigate |
> |---|---|
> | [OpenClaw](https://docs.openclaw.ai/concepts/compaction) | Pluggable context engines, pruning, structured summaries and recovering omitted information |
> | [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-compaction.test.ts) | Compaction during active conversations, persistence, concurrency and crash recovery |
> | [Codex CLI](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/tests/suite/compact_resume_fork.rs) | Preserving task continuity, repeated compaction, resuming and forking conversations |
>
> ## All the context questions
>
> ### Context assembly
>
> - **Q50.** Who owns context assembly? Oil, the application or a replaceable Blood service?
> - **Q59.** Can contributors transform existing context or only add to it?
> - **Q60.** How do we handle ordering, conflicting information and duplication?
> - **Q61.** When do contributors run? What can we cache? What happens when they fail?
>
> ### Context selection
>
> - **Q62.** What context follows a long-lived agent across conversations?
> - **Q63.** How do we preserve the distinction between trusted instructions and untrusted information?
> - **Q64.** How do permissions influence which tools and information the model sees?
> - **Q58.** What happens when information becomes stale, gets deleted or is no longer accessible?
>
> ### Context window management
>
> - **Q65.** Who manages token budgets and reserves room for subsequent model calls?
> - **Q66.** How do we handle enormous tool results, images and attachments?
> - **Q67.** What happens when we exceed the context window or switch to a smaller model?
>
> ### Compaction
>
> - **Q68.** When should compaction happen? Automatically, manually, in the background?
> - **Q57.** What must survive compaction verbatim?
> - **Q69.** Who performs compaction? The current model, a cheaper model, the provider or deterministic code?
> - **Q70.** How do we prevent information loss across repeated compactions?
>
> ### Durability
>
> - **Q71.** What needs to be persisted alongside a summary?
> - **Q72.** What happens when new information arrives during compaction?
> - **Q73.** How should context behave when resuming, restarting or forking a conversation?
>
> ### Observability and evals
>
> - **Q74.** Can we inspect exactly what the model received and why?
> - **Q75.** How do we evaluate whether compaction actually works well?
>
> I've also recorded a proposed experiment for comparing all three implementations against the same Fridgedoor scenario. We've reviewed sources only so far.
>
> ---
>
> ## What else is left at the agent loop layer?
>
> Looking back at our [architecture](../../../docs/architecture.md), I think we have two major areas remaining before moving up a level.
>
> | Component | Status |
> |---|---|
> | Model provider | Agreed |
> | Storage | Agreed |
> | Tools | Agreed |
> | Permissions | Agreed |
> | Context | Deferred for research |
> | **Events** | Open |
> | **Run control** | Open |
>
> **Events** covers streaming, lifecycle hooks, observing tool calls, progress updates, subscriptions and how the outside world knows what the agent is doing.
>
> **Run control** covers cancellation, interruption, steering, queued messages, retries, timeouts, token budgets, spending limits and termination conditions.
>
> I'd tackle **events** next. There's an interesting relationship between events, storage and durability that we haven't explored yet.

## Run 41

**User** · `41.1` · 2026-12-31 04:21:30.920Z

> Yea let’s talk about events. Explore what pi has and the agents package since I’m most familiar with that

**Assistant update** · `41.2` · 2026-12-31 04:21:33.565Z

> I’ll trace one tool call through Pi and Cloudflare’s `agents` package, then compare what the loop, the application, and a reconnecting client can each observe.

**Assistant update** · `41.37` · 2026-12-31 04:22:46.878Z

> One detail matters for Oil’s permission model. Pi emits `tool_execution_start` before its permission hook can block the call. A child’s denied request could look like a deletion had started. I’ll use that case to distinguish what the model requested, what actually ran, and what a client can safely display.

**Assistant** · `41.40` · 2026-12-31 04:23:46.522Z

> I think there are some interesting ideas to borrow from both. Pi gives us a really clean vocabulary for describing what happens inside an agent loop. Cloudflare has some more interesting ideas around how consumers observe that agent over time.
>
> ## 1. How Pi handles events
>
> Pi has a typed `AgentEvent` union with ten event types.
>
> | Scope | Events |
> |---|---|
> | Agent | `agent_start`, `agent_end` |
> | Turn | `turn_start`, `turn_end` |
> | Message | `message_start`, `message_update`, `message_end` |
> | Tool | `tool_execution_start`, `tool_execution_update`, `tool_execution_end` |
>
> You subscribe directly to the agent.
>
> ```typescript
> agent.subscribe((event) => {
>   switch (event.type) {
>     case "message_update":
>       // Stream the response
>       break
>     case "tool_execution_start":
>       // Show tool activity
>       break
>     case "agent_end":
>       // Update the UI
>       break
>   }
> })
> ```
>
> [Pi event definitions](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/types.ts#L535-L558) · [Subscription implementation](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent.ts#L270-L283)
>
> Something I particularly like is the distinction between an agent and a turn.
>
> Imagine asking Fridgedoor what we can make for dinner before soccer.
>
> ```text
> agent_start
>   turn_start
>     message_start
>     message_update ...
>     message_end
>     tool_execution_start   get_calendar_events
>     tool_execution_end
>     message_start          tool result
>     message_end
>   turn_end
>   turn_start
>     message_start
>     message_update ...
>     message_end            dinner suggestion
>   turn_end
> agent_end
> ```
>
> One user interaction, two turns, one agent run.
>
> One interesting implementation detail is that **Pi awaits its subscribers in subscription order**. A slow subscriber can slow down the agent itself.
>
> ## 2. How Cloudflare Agents handles events
>
> Cloudflare has several different mechanisms depending on who's consuming the information.
>
> | Mechanism | Purpose |
> |---|---|
> | `setState()` | Persist and synchronize application state |
> | `onStateChanged()` | React to persisted state changes |
> | `lifecycle.events.emit()` | Publish diagnostic events from capabilities |
> | `ThinkHarness` | Subscribe to AI SDK session events |
> | `PiHarness` | Watch a Pi Durable conversation |
> | `AIChatAgent` | Stream and resume chat responses |
>
> The recent capability refactor is particularly relevant here. Each capability can emit its own diagnostic events through the shared lifecycle. The lifecycle handles routing them and isolating failures.
>
> [Lifecycle events](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/lifecycle/capability.ts#L30-L34) · [State synchronization](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/index.ts#L1652-L1697) · [ThinkHarness events](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/events.ts#L18-L55)
>
> ## 3. Where Pi Durable gets interesting
>
> This is probably the most relevant discovery for Oil.
>
> Pi Durable exposes a `watch()` interface. Cloudflare's PiHarness exposes that same interface.
>
> Conceptually, it works like this.
>
> ```typescript
> const watch = await session.watch()
>
> // Render everything currently happening
> render(watch.value)
>
> // Receive subsequent changes
> watch.start(async ({ value }) => {
>   render(value)
> })
> ```
>
> The current view includes things like:
>
> - Conversation history
> - The partially streamed assistant response
> - Currently executing tools
> - Pending messages
> - Token usage
> - Failures
>
> Imagine opening Fridgedoor on your phone halfway through an agent run.
>
> The agent is already planning dinners. You immediately see what it's doing, including the partially generated response. You can close the app, open it on your laptop and continue watching.
>
> You don't need to have been there when the agent started.
>
> Pi Durable can also combine updates when an observer is slow. It even distinguishes progress visible to observers from progress that has been flushed to durable storage.
>
> [Pi Durable watches](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L588-L638) · [Cloudflare PiHarness](https://developers.cloudflare.com/agents/harnesses/pi/)
>
> ## 4. What I'm thinking for Oil
>
> I think we might have three separate responsibilities here.
>
> ```text
> Agent Loop
>   │
>   ├── Events
>   │     ├── Streaming
>   │     ├── Observability
>   │     ├── Logging
>   │     └── Evals
>   │
>   ├── Storage
>   │     ├── Conversation history
>   │     └── Execution state
>   │
>   └── Watch
>         ├── Current state
>         ├── Live updates
>         └── Reconnection
> ```
>
> **Events** describe what just happened.
>
> **Storage** records what needs to survive.
>
> **Watch** describes what is happening right now.
>
> Blood's DI fits nicely here. The community [agent-toolkit](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood#L23-L36) already implements an injectable `AgentEvents` service with a recording interface. You can imagine how useful that would be for deterministic evals.
>
> I've recorded the [research](../../../docs/explorations/events.md) and [six open questions](../../../docs/questions.md#events). Nothing decided yet.
>
> ## The first decision
>
> I'd be inclined to start with something very similar to Pi's typed events, with an array of event subscribers supplied by the outer layers. I'd consider Watch a higher-level capability we can build once we understand the interaction between events and storage.
>
> **The question I have is whether an event subscriber should ever be able to influence the execution of the agent.**
>
> For example, should a subscriber be able to pause, cancel or prevent an action? Or should subscribers be purely observational, with anything that affects execution handled through explicit hooks in the loop?
>
> I'm leaning toward purely observational. It would give us a much clearer separation between events, permissions and run control.

## Run 42

**User** · `42.1` · 2026-12-31 04:28:03.331Z

> What would a subscriber be?

**Assistant** · `42.2` · 2026-12-31 04:28:06.801Z

> A subscriber is just a piece of code that registers an interest in events emitted by the agent.
>
> Imagine configuring a Fridgedoor agent like this (TypeScript pseudocode for familiarity).
>
> ```typescript
> const agent = new Agent({
>   model: openai,
>   storage: sqlite,
>   tools: fridgedoorTools,
>   subscribers: [
>     logger,
>     websocket,
>     analytics,
>   ],
> })
> ```
>
> Each subscriber receives events and decides what to do with them.
>
> ### Logger
>
> ```typescript
> const logger = (event) => {
>   console.log(event)
> }
> ```
>
> ### WebSocket
>
> ```typescript
> const websocket = (event) => {
>   if (event.type === "message_update") {
>     connection.send(event.delta)
>   }
> }
> ```
>
> ### Analytics
>
> ```typescript
> const analytics = (event) => {
>   if (event.type === "tool_execution_end") {
>     metrics.record(event.toolName, event.duration)
>   }
> }
> ```
>
> ### Evals
>
> This is where I think it gets particularly useful for us.
>
> ```typescript
> const recorder = (event) => {
>   events.push(event)
> }
> ```
>
> After an eval completes, you could assert that:
>
> - The agent called the correct tools.
> - The agent never attempted a forbidden operation.
> - The agent completed within three turns.
> - The agent stayed within its token budget.
>
> The agent loop has no knowledge of any of these implementations.
>
> In Blood, we could supply these through DI, potentially in a similar fashion to how we've discussed supplying storage exporters.
>
> The distinction I was getting at earlier is whether a subscriber could also do something like this:
>
> ```typescript
> const budgetEnforcer = (event) => {
>   if (event.totalTokens > 10000) {
>     agent.cancel()
>   }
> }
> ```
>
> My inclination is that this belongs in run control, which we'll explore next. I'd keep subscribers focused on observing what happens.

## Run 43

**User** · `43.1` · 2026-12-31 04:38:19.759Z

> Yea I agree, subscribers should be purely observational. Any other open questions? I like your 3 tier approach, events storage watch

**Assistant update** · `43.2` · 2026-12-31 04:38:23.482Z

> I’ll record Events, Storage, and Watch as separate responsibilities, then check which questions about subscribers and recovery still need a decision.

**Assistant** · `43.6` · 2026-12-31 04:39:06.914Z

> Recorded [D11 — Events, Storage and Watch](../../../docs/decisions/events.md) and updated the [architecture map](../../../docs/architecture.md).
>
> Subscribers are purely observational. I've placed Watch higher in the architecture since it builds on the other two.
>
> There are six remaining open questions.
>
> | Question | My inclination |
> |---|---|
> | **Event durability** — Which events must survive a crash? | Persist meaningful state transitions. Allow streaming progress to be ephemeral. |
> | **Reconnection** — Should Watch replay missed events or return current state? | Current state followed by live updates, like Pi Durable. |
> | **Event identity** — How do we correlate events across retries and parallel tool calls? | Stable run, turn, message and tool call IDs. |
> | **Subscriber failures** — What happens when a subscriber fails or falls behind? | Isolate failures from execution. |
> | **Visibility** — Who can subscribe and what can they see? | Integrate with application authorization. |
> | **Event history** — Do we need a separate persistent event log? | Defer until we understand our storage implementation better. |
>
> All six are [recorded here](../../../docs/questions.md#events).
>
> I think most of these can wait until implementation. **The one I'd settle now is event durability.**
>
> For example, consider these hypothetical events.
>
> ```text
> run_started              Durable
> message_delta            Ephemeral
> tool_requested           Durable
> tool_execution_progress  Ephemeral
> tool_completed           Durable
> approval_requested       Durable
> message_completed        Durable
> run_completed            Durable
> ```
>
> My thinking is that the durable events correspond to state transitions we already need to persist for recovery. We could derive them from successful storage commits.
>
> The ephemeral events could be emitted directly by the loop.
>
> That also gives us a useful guarantee. When a subscriber receives `tool_completed`, the result has already been saved and is available for recovery.
>
> Does that distinction make sense to you?

## Run 44

**User** · `44.1` · 2026-12-31 04:40:57.780Z

> It does make sense. Let’s lock that in

**Assistant update** · `44.2` · 2026-12-31 04:40:59.534Z

> I’ll record the durability rule and clarify what `tool_completed` guarantees, including what happens if the process crashes between saving the result and notifying subscribers.

**Assistant** · `44.5` · 2026-12-31 04:41:35.662Z

> Locked in as [D12 — Event durability](../../../docs/decisions/event-durability.md).
>
> - **Durable events** are emitted after the primary store commits the corresponding state transition.
> - **Ephemeral events** are emitted immediately and may be lost during recovery.
>
> Receiving `tool_completed` guarantees the result is recoverable. Guaranteed delivery to subscribers remains an open question.
>
> I've updated the [architecture map](../../../docs/architecture.md) and recorded a future crash recovery experiment.
>
> That leaves **run control** as our next major agent loop responsibility.

## Run 45

**User** · `45.1` · 2026-12-31 04:46:31.437Z

> Yea let’s talk about run control. What do pi and Cloudflare do here?

**Assistant update** · `45.2` · 2026-12-31 04:46:34.852Z

> I’ll trace what Pi and Cloudflare do when a user corrects a request, hits stop, or comes back after an interruption. I’ll also check where they enforce limits and retries.

**Assistant update** · `45.27` · 2026-12-31 04:47:36.985Z

> Cloudflare’s `PiHarness` delegates run control to Pi Durable, while `AIChatAgent` and `ThinkHarness` handle incoming messages differently. The key distinction for Fridgedoor is that steering changes what the model sees next. A tool already running can still finish.

**Assistant** · `45.30` · 2026-12-31 04:48:29.302Z

> Run control is interesting because it touches almost everything we've already decided on. It's responsible for determining **when the agent should continue, wait, change direction or stop.**
>
> I found some particularly interesting differences between Pi and Cloudflare.
>
> ## 1. Pi's approach
>
> Pi has four primary methods for interacting with an agent.
>
> | Method | Behavior |
> |---|---|
> | `prompt()` | Start a new interaction. Reject if already busy. |
> | `steer()` | Inject a message into the current work after the current tool round. |
> | `followUp()` | Queue a message for when the agent would otherwise finish. |
> | `abort()` | Signal the current run to stop. |
>
> [Pi agent implementation](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent.ts#L312-L365)
>
> The distinction between steering and following up is worth exploring.
>
> Imagine Fridgedoor is planning dinners for the week.
>
> ```text
> User: Plan dinners for this week
>
> Agent: Checking the calendar...
> Agent: Looking up recipes...
>
> User: Actually, we're going vegetarian this week
> ```
>
> **Steering** would incorporate that correction into the current planning process.
>
> **Following up** would let the agent finish its original plan before processing the vegetarian request.
>
> Pi implements these with two separate message queues that the loop checks at different points.
>
> ```text
> Start run
>   │
>   ├── Call model
>   ├── Execute tools
>   ├── Check steering queue
>   │     └── Continue with new instructions
>   ├── More work?
>   │     └── Continue loop
>   ├── Check follow-up queue
>   │     └── Start next interaction
>   └── Finish
> ```
>
> Pi also exposes a `finishTurn` hook that can explicitly end or extend the loop. That's a natural place to implement execution limits.
>
> [Pi agent loop](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/agent/src/agent-loop.ts#L275-L329)
>
> ## 2. Pi Durable
>
> Pi Durable adds persistence and recovery to these concepts.
>
> | Feature | Behavior |
> |---|---|
> | Inbox | Persists queued messages |
> | `maxTurns` | Limits tool rounds within a run |
> | `continue()` | Starts another run using the existing conversation |
> | Retry policy | Configurable retries and backoff |
> | Tool recovery | Only automatically repeats tools explicitly marked safe |
> | Suspension | Allows tools to wait for external signals or approvals |
> | Cancellation | Can withdraw queued inputs or abort running work |
>
> One thing I particularly like is how it handles **suspension**.
>
> Imagine the agent wants to add groceries and requires approval.
>
> ```text
> Agent requests add_groceries
>   │
>   ├── Permission check
>   ├── Approval required
>   ├── Persist pending work
>   └── Sleep
>
>        ...three days pass...
>
>   ├── Parent approves
>   ├── Wake agent
>   ├── Recheck permissions
>   └── Execute tool
> ```
>
> There doesn't need to be a running process during those three days.
>
> [Pi Durable approval gates](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L793-L823) · [Busy conversations](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L640-L674)
>
> ## 3. Cloudflare's approach
>
> Cloudflare actually has several approaches depending on which abstraction you're using.
>
> ### AIChatAgent
>
> This is probably the most familiar to you. It exposes a `messageConcurrency` configuration.
>
> | Strategy | Behavior |
> |---|---|
> | `queue` | Process every submission in order. Default. |
> | `latest` | Only run the latest overlapping submission. |
> | `merge` | Combine queued user messages into one turn. |
> | `drop` | Ignore overlapping submissions. |
> | `debounce` | Wait for a quiet period before processing the latest submission. |
>
> I quite like `merge` for a conversational agent. People frequently send multiple messages in quick succession.
>
> Cloudflare also provides request cancellation, configurable recovery budgets and a timeout for stalled model streams.
>
> [AIChatAgent concurrency](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/index.ts#L514-L531) · [Recovery configuration](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/ai-chat/src/index.ts#L309-L338)
>
> ### ThinkHarness vs PiHarness
>
> Interestingly, Cloudflare's two harnesses have different capabilities.
>
> | Capability | ThinkHarness | PiHarness |
> |---|---|---|
> | Follow-up queue | Yes | Yes |
> | Steering | No | Yes |
> | Cancellation | Yes | Yes |
> | Durable recovery | Yes | Yes |
> | Default execution limit | 10 model calls | Unlimited tool rounds |
> | Configurable tool recovery | Yes | Yes |
>
> [ThinkHarness configuration](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/think/types.ts#L805-L826) · [PiHarness documentation](https://developers.cloudflare.com/agents/harnesses/pi/)
>
> Cloudflare's PiHarness delegates run control to Pi Durable. Cloudflare provides SQLite storage and the ability to wake a Durable Object when work needs to resume.
>
> That's a particularly useful architectural reference for Oil.
>
> ## 4. What Blood already has
>
> The community agent-toolkit has two injectable services that are relevant here.
>
> - `AgentQueues` — manages steering and follow-up messages.
> - `AgentCancel` — manages cooperative cancellation.
>
> [Blood service definitions](https://github.com/daemtri/agent-toolkit/blob/a360f43649d2ee6aa4ea03daacef86cd25a70af2/packages/agent-core/services.blood#L84-L107)
>
> ## 5. What I'm thinking for Oil
>
> I think run control breaks down into five responsibilities that we should discuss independently.
>
> ```text
> Agent Loop
>   └── Run Control
>         ├── Message handling
>         │     ├── Steering
>         │     └── Follow-ups
>         ├── Cancellation
>         ├── Execution limits
>         │     ├── Turns
>         │     ├── Tokens
>         │     ├── Cost
>         │     └── Time
>         ├── Retry policies
>         └── Suspension and resumption
> ```
>
> Some of these will depend heavily on our durability implementation.
>
> I've documented the [research and references](../../../docs/explorations/run-control.md) and [open questions](../../../docs/questions.md#run-control).
>
> ## Let's start with message handling
>
> I lean toward supporting Pi's steering and follow-up primitives at the loop level. Cloudflare's additional concurrency strategies could be implemented by the outer layers before submitting messages to the loop.
>
> The interesting question is **who decides whether a new message is steering or a follow-up?**
>
> In a coding agent like Pi, the user can explicitly choose. In a conversational agent like Fridgedoor, someone is just typing into a chat box.
>
> My inclination is to leave that decision to the application and have Oil expose both primitives.

## Run 46

**User** · `46.1` · 2026-12-31 04:57:40.267Z

> Yea I agree, let’s expose both and let the application decide. Let’s move on to cancellation

**Assistant update** · `46.2` · 2026-12-31 04:57:43.139Z

> I’ll record that Oil exposes both steering and follow-ups, with the application choosing between them. Then I’ll look at what cancellation can guarantee when a tool is already running or waiting for approval.

**Assistant** · `46.15` · 2026-12-31 04:59:15.107Z

> Locked in [D13 — Steering and follow-ups](../../../docs/decisions/message-handling.md). Oil exposes both primitives, and the application decides when to use each.
>
> ## Cancellation
>
> I think there are two interesting questions here. **What are we cancelling, and what guarantees does cancellation provide?**
>
> ### 1. What are we cancelling?
>
> Cloudflare's [PiHarness implementation](https://github.com/cloudflare/agents/blob/d7f3982ef27e57119630d9b613fbd45ad2dbfe14/packages/agents/src/harness/pi/harness.ts#L1163-L1183) makes some useful distinctions.
>
> | Operation | Behavior |
> |---|---|
> | Abort a wait | The caller stops waiting. The agent continues working. |
> | Abort a queued operation | Remove that specific input from the queue. |
> | Abort an active operation | Stop the run it belongs to. |
> | Abort a session | Stop active work and withdraw queued inputs, with exceptions. |
>
> This becomes particularly important for our long-lived agents.
>
> Imagine Fridgedoor has the following responsibilities.
>
> ```text
> Household Agent
>   ├── Recurring Sunday dinner planning
>   ├── Thread A
>   │     ├── Planning tonight's dinner (running)
>   │     └── Check tomorrow's chores (queued)
>   └── Thread B
>         └── Reviewing grocery list (running)
> ```
>
> If someone presses Stop in Thread A, I'd expect Thread B and the recurring schedule to be completely unaffected.
>
> ### 2. How does cancellation actually work?
>
> Blood already provides some useful primitives in its [standard library](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md#L10-L26).
>
> - `Task.cancel()`
> - `CancelToken`
> - `CancelSource`
> - `with_timeout()`
>
> Even its [MCP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/client/client.blood#L441-L483) supports cancelling pending requests.
>
> This gives us **cooperative cancellation**. We signal to running work that it should stop, and the work responds to that signal.
>
> For Oil, we'll also need durable cancellation. Imagine cancelling an agent that's been asleep for three days waiting for approval. There may be no active process to signal.
>
> I'm thinking we'd have two distinct state transitions.
>
> ```text
> Running
>    │
>    ▼
> Cancellation requested  ← Persisted
>    │
>    ├── Prevent additional tool dispatch
>    ├── Signal active work to stop
>    ├── Resolve outstanding work
>    │
>    ▼
> Cancelled               ← Persisted
> ```
>
> Both would follow our durable event rules.
>
> ### 3. Cancellation doesn't imply rollback
>
> This is where our lost receipt discussion comes back.
>
> If the agent has already sent `add_groceries` to an MCP server when the user presses Stop, we have three possible outcomes.
>
> - The request was cancelled before execution.
> - The groceries were already added.
> - We don't know whether the groceries were added.
>
> The [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/cancellation) explicitly allows servers to ignore cancellation requests when work has already completed or cannot be cancelled.
>
> Oil needs to preserve that distinction.
>
> ---
>
> I've recorded the [cancellation exploration](../../../docs/explorations/cancellation.md).
>
> **My first inclination is to expose cancellation at three levels.**
>
> - **Operation** — withdraw a specific queued input.
> - **Run** — cancel the current execution, including its steering messages.
> - **Thread** — cancel the current execution and clear its queue.
>
> I'd also keep disconnecting from a Watch completely independent of cancellation.
>
> The question I'm interested in is what happens to follow-ups when we cancel a run. Should they automatically start executing, remain queued until explicitly resumed, or should we let the application decide?

## Run 47

**User** · `47.1` · 2026-12-31 05:03:00.228Z

> Let’s talk about your thread a and b scenario. That doesn’t make sense to me. In Fridgedoor it’s a single agent without threads, like GrokBot

**Assistant update** · `47.2` · 2026-12-31 05:03:03.877Z

> I assumed Fridgedoor gave family members separate chat threads. I’ll correct that in the notes and revisit Stop using one long-lived household agent.

**User · steering** · `47.4` · 2026-12-31 05:03:35.775Z

> It’s either a long lived agent with a single thread or a normal one agent : one thread set up

**Assistant update** · `47.5` · 2026-12-31 05:03:38.660Z

> Got it. Both setups are one agent to one thread. The difference is how long the agent lives and what it can do between messages. I’ll update Oil’s lifetime decision and remove the multi-thread example.

**Assistant** · `47.9` · 2026-12-31 05:04:29.737Z

> I misunderstood the relationship between agents and threads. Both configurations are **one agent to one thread**.
>
> ### Normal agent
>
> ```text
> Agent A ── Thread A
> Agent B ── Thread B
> Agent C ── Thread C
> ```
>
> Each conversation gets its own agent.
>
> ### Long-lived agent (Fridgedoor)
>
> ```text
> Household Agent
>   └── Single ongoing thread
>         ├── Sunday dinner planning
>         ├── Monday chore questions
>         ├── Tuesday grocery approval
>         └── ...
> ```
>
> The same agent persists indefinitely, receives messages, wakes up on schedules and maintains its responsibilities.
>
> I've corrected the [agent lifetime decision](../../../docs/decisions/agent-lifetimes.md) and related documentation.
>
> This actually surfaces a more interesting question before we settle cancellation.
>
> Imagine the following conversation.
>
> > **Agent:** I've planned dinners for the week. Would you like me to add the ingredients to your grocery list?
> >
> > **Parent:** What chores are due tomorrow?
> >
> > **Agent:** Take out the trash and clean the kitchen.
> >
> > **Parent:** Yeah, go ahead and add those groceries.
>
> How should we model that internally?
>
> - **Option A:** The dinner planning run is suspended, another run handles the chore question, and the original run resumes upon approval.
> - **Option B:** The dinner planning run finishes with a pending approval stored in state. The chore question and subsequent approval each start new runs.
>
> Both happen within the same thread.
>
> I'm leaning toward **Option B** for this scenario. It would allow us to have a single active agent loop at a time while maintaining any number of outstanding responsibilities.

## Run 48

**User** · `48.1` · 2026-12-31 05:05:59.633Z

> I’m not sure, we should record scenarios like this to explore further in the future

**Assistant update** · `48.2` · 2026-12-31 05:06:02.029Z

> I’ll save the dinner-and-chores exchange as an open scenario and give future examples a place alongside it. I’ll keep both designs open and spell out how we could compare them later.

**Assistant** · `48.6` · 2026-12-31 05:06:38.816Z

> I've created a [Scenarios to revisit](../../../docs/scenarios/README.md) collection alongside our decisions and explorations.
>
> The [pending grocery approval scenario](../../../docs/scenarios/pending-grocery-approval.md) captures the conversation, both proposed designs, and variations involving cancellation, restarts, changed permissions and duplicate approvals.
>
> I've also indexed three earlier scenarios.
>
> - The lost grocery receipt
> - A calendar correction during compaction
> - A phone disconnecting during a reply
>
> **No decision made on Q88.** We'll continue collecting scenarios as we encounter them. Eventually, these could make excellent integration tests and evals for Oil.

## Run 49

**User** · `49.1` · 2026-12-31 05:12:13.809Z

> Okay so back to cancellation, what else do we need to decide on?

**Assistant update** · `49.2` · 2026-12-31 05:12:17.660Z

> I’ll check the open questions against the decisions we’ve already made and separate what we can settle now from what depends on the deferred approval scenario.

**Assistant** · `49.5` · 2026-12-31 05:12:38.377Z

> I think we have six decisions to make around cancellation, independent of the scenario we just deferred.
>
> | Decision | My inclination |
> |---|---|
> | **Scope** | Allow cancelling an individual run or withdrawing a queued input. |
> | **Durability** | Persist cancellation requests so they survive restarts. |
> | **Propagation** | Signal all active model calls, tools and child tasks belonging to the cancelled run. |
> | **Queue behavior** | Discard steering messages associated with the run. Let the application decide what happens to follow-ups. |
> | **Authorization** | Let the application determine who can cancel which runs. |
> | **Unresponsive tools** | Give tools a configurable grace period to stop, then record any unresolved outcomes. |
>
> There are also some implementation details we can defer until later.
>
> - What happens when cancellation arrives twice?
> - What happens when a run finishes just before cancellation arrives?
> - What happens when a tool returns successfully after cancellation?
> - How do we handle cancellation racing with a retry or approval?
>
> I've added these to the [cancellation exploration](../../../docs/explorations/cancellation.md) and [open questions](../../../docs/questions.md#run-control).
>
> ## The first decision I'd make
>
> Given our clarified one-agent-to-one-thread relationship, I think cancellation should target **a run or a queued input**.
>
> Conceptually:
>
> ```typescript
> agent.cancel(runId)
> agent.withdraw(inputId)
> ```
>
> Cancelling a run would leave the agent alive, its conversation history intact and its standing responsibilities unaffected.
>
> For example, cancelling this Sunday's dinner planning would have no effect on next Sunday's scheduled planning.
>
> I'd also keep disconnecting from Watch entirely independent of cancellation.
>
> Do you think we need anything beyond those two cancellation primitives?

## Run 50

**User** · `50.1` · 2026-12-31 05:15:09.444Z

> Hmm, can’t I answer all these at implementation time?

**Assistant** · `50.2` · 2026-12-31 05:15:13.196Z

> Yes, absolutely. I think we're getting too far into implementation details for where we are in the exploration.
>
> At this stage, I think we only need to establish that:
>
> - Oil supports cooperative cancellation.
> - Cancellation is durable and survives restarts.
> - Cancelling work leaves the agent alive.
> - Cancellation doesn't guarantee rollback of external side effects.
>
> Everything else can remain an open question until we start implementing and have concrete code to reason about.
>
> I'd apply that same philosophy going forward. **Decide the architectural principles, document the interesting questions, and defer implementation decisions until we have something to test.**
>
> That leaves execution limits, retry policies, and suspension and resumption under run control.

## Run 51

**User** · `51.1` · 2026-12-31 05:16:06.236Z

> Yeah record these questions and we can move on with your principle applied

**Assistant update** · `51.2` · 2026-12-31 05:16:08.284Z

> I’ll record the four cancellation principles, keep the implementation questions open, and apply the same approach to execution limits.

**Assistant** · `51.6` · 2026-12-31 05:16:56.611Z

> Recorded [D14 — Cancellation](../../../docs/decisions/cancellation.md) and deferred the [seven implementation questions](../../../docs/questions.md#cancellation).
>
> I've also updated the project's working guidelines so future agents follow the same principle of deciding architecture now and implementation details later.
>
> ## Execution limits
>
> I think this one is relatively straightforward at the architectural level.
>
> Oil should support configurable limits on agent execution.
>
> | Limit | Example |
> |---|---|
> | Turns | Maximum 20 model calls |
> | Tokens | Maximum 100,000 tokens |
> | Cost | Maximum $2 per run |
> | Time | Maximum 5 minutes |
> | Tool calls | Maximum 50 executions |
>
> I'd propose four principles.
>
> - **Application-configurable.** The outer layers supply execution limits.
> - **Enforced by the loop.** Limits work independently of event subscribers.
> - **Durable.** Restarting a run preserves its consumed budget.
> - **Observable.** The caller can determine which limit terminated execution.
>
> We can defer defaults, accounting methodology, how suspended time is treated and whether limits can be extended during execution.
>
> One additional thought is that a long-lived agent might eventually need aggregate budgets, such as a maximum daily spend. I'd consider that a higher-level capability built on top of per-run limits.
>
> Does that feel like the right boundary?

## Run 52

**User** · `52.1` · 2026-12-31 05:21:48.266Z

> Uhh where are those project guidelines? Is the implementation agent going to read that?

**Assistant update** · `52.2` · 2026-12-31 05:21:51.635Z

> I’ll check where the guidelines live, whether Git tracks them, and when a new Codex agent would load them. I’ll use the OpenAI docs skill to verify that last part.

**Assistant** · `52.5` · 2026-12-31 05:22:01.813Z

> They're in [AGENTS.md](../../../AGENTS.md) at the root of the Oil repository.
>
> **Yes, a new Codex agent started in the Oil repository will automatically read it**, according to [Codex's instruction discovery rules](https://developers.openai.com/codex/guides/agents-md/).
>
> It currently contains instructions covering:
>
> - The learning-focused mission.
> - Which documentation to read first.
> - Working through one architectural decision at a time.
> - Deferring implementation questions until there's code to test.
> - Recording decisions, research, references and scenarios.
> - Maintaining a handoff for subsequent agents.
>
> One thing to flag is that **nothing in Oil has been committed yet**. The guidelines will work for an agent using the existing local directory, but they won't carry over to a fresh clone or separate worktree until committed.

## Run 53

**User** · `53.1` · 2026-12-31 05:23:06.230Z

> Everything looks good on execution limits

**Assistant update** · `53.2` · 2026-12-31 05:23:08.572Z

> I’ll record the execution-limit principles, keep the example numbers as illustrations, and move on to retries using the grocery receipt scenario.

**Assistant** · `53.5` · 2026-12-31 05:23:49.878Z

> Locked in [D15 — Execution limits](../../../docs/decisions/execution-limits.md). Application-configurable, enforced by the loop, durable across restarts and observable.
>
> ## Retry policies
>
> I think we can keep this fairly straightforward as well.
>
> There are three categories of failures to consider.
>
> | Failure | Example | Proposed behavior |
> |---|---|---|
> | Model | Rate limit, timeout, service unavailable | Retry transient failures |
> | Tool | Calendar lookup times out | Retry when safe |
> | Side effect | Grocery write succeeds but response is lost | Require evidence that repeating is safe |
>
> Both Pi Durable and Cloudflare's ThinkHarness allow tools to explicitly declare whether they can safely be repeated after an interruption.
>
> I'd propose these principles for Oil.
>
> - **Configurable.** Applications can supply retry policies.
> - **Bounded.** Retries respect execution limits.
> - **Durable.** Retry attempts and pending retries survive restarts.
> - **Safe by default.** Tools must explicitly declare when automatic retries are safe.
> - **Cancellable.** Cancellation prevents further retries.
>
> We can defer backoff strategies, default attempt counts, error classification and coordination with provider-level retries until implementation.
>
> I've recorded the [retry exploration](../../../docs/explorations/run-control.md#retry-policies).
>
> The only architectural question I'd raise is whether we want retry policies configurable both **globally and per tool**. I'd lean toward supporting both.

## Run 54

**User** · `54.1` · 2026-12-31 05:24:46.877Z

> Okay that all sounds good

**Assistant update** · `54.2` · 2026-12-31 05:24:49.116Z

> I’ll record the retry principles, including global and per-tool policies, then move on to suspension and resumption. I’ll keep the grocery approval scenario open.

**Assistant** · `54.8` · 2026-12-31 05:25:41.546Z

> Locked in [D16 — Retry policies](../../../docs/decisions/retry-policies.md), including global and per-tool configuration.
>
> Interestingly, [Blood's HTTP client](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/http/client/retry.blood#L1-L48) already supports exponential backoff, jitter, deadlines and idempotency checks. We can explore reusing those during implementation.
>
> ## Suspension and resumption
>
> This is the last outstanding responsibility under run control, and arguably where Oil starts becoming a durable agent framework.
>
> I'd propose five principles.
>
> - **Durable suspension.** An agent can persist outstanding work and release the running process.
> - **Time-based resumption.** Work can resume when a specified time arrives.
> - **Signal-based resumption.** Work can resume in response to an external event.
> - **Host independence.** Oil defines what needs to resume. The host provides the mechanism for waking it.
> - **Safe resumption.** Recheck cancellation, permissions and remaining execution budgets before continuing.
>
> The host independence piece is particularly interesting.
>
> | Host | Potential wakeup mechanism |
> |---|---|
> | Local Blood process | Background scheduler and SQLite |
> | Cloudflare Durable Object | Alarms |
> | Test environment | Simulated clock and injected signals |
>
> This would also give us deterministic testing of an agent that waits three days without actually waiting three days.
>
> I've recorded the [exploration](../../../docs/explorations/run-control.md#suspension-and-resumption), keeping our earlier grocery approval scenario unresolved.
>
> I'd lean toward treating suspension and resumption as foundational capabilities of Oil, while leaving recurring schedules and other autonomous behaviors to higher layers.

## Run 55

**User** · `55.1` · 2026-12-31 05:27:27.294Z

> Yes all sounds good

**Assistant update** · `55.2` · 2026-12-31 05:27:29.598Z

> I’ll record suspension and resumption as foundational capabilities, with wakeups handled by the host. Then I’ll check the architecture map for the next question to tackle.

**Assistant** · `55.5` · 2026-12-31 05:28:09.180Z

> Recorded [D17 — Suspension and resumption](../../../docs/decisions/suspension-and-resumption.md).
>
> That completes our architectural exploration of run control.
>
> ## Where we stand
>
> ```text
> Agent
>   ├── Long-term memory
>   ├── Watch
>   └── …
>       └── Agent Loop
>             ├── Model provider
>             ├── Storage
>             ├── Tools
>             ├── Permissions
>             ├── Events
>             ├── Context (deferred)
>             └── Run control
>                   ├── Steering and follow-ups
>                   ├── Cancellation
>                   ├── Execution limits
>                   ├── Retry policies
>                   └── Suspension and resumption
> ```
>
> We now have **17 decisions and 95 tracked questions** in the repository.
>
> ## What's next?
>
> Before moving further up the architecture, I think we should explore the **durable execution model** itself.
>
> We've established what the agent loop needs to support. We haven't established how it survives process death and reconstructs its execution.
>
> Specifically, I'd like to explore three approaches.
>
> - **Checkpointing** — save the current execution state and resume from it.
> - **Event sourcing** — reconstruct execution state from recorded events.
> - **Deterministic replay** — rerun execution using previously recorded results.
>
> This is where I think comparing Pi Durable, Temporal, Cloudflare Workflows and Yielded would be particularly valuable. It's also arguably the most interesting part of our original learning mission.

## Run 56

**User** · `56.1` · 2026-12-31 05:39:32.229Z

> Hmm I want start poking at evals just a touch. To ensure that we’re going to leave the door open for correct DI points

**Assistant update** · `56.2` · 2026-12-31 05:39:35.160Z

> I’ll trace one Fridgedoor eval through the decisions we’ve made and compare it with the DI pattern in your Promptfoo setup. The goal is to spot any missing places to swap dependencies before we settle the execution model.

**Assistant update** · `56.9` · 2026-12-31 05:40:04.060Z

> Your Promptfoo setup keeps the real tool handler and swaps the API it calls. That’s the gap I’ll flag for Oil. Blood treats stored callbacks differently from inline ones, so how Oil registers tools could determine whether an eval can still inject a fake service underneath a handler.

### Compaction 3

**2026-12-31T05:40:33.611Z** · `56.12` · Codex line 2632 · Adjacent input counts 186,214 → 30,071.

[Read the findings](README.md#what-changed-at-each-boundary) · [Inspect the record](compactions.json)

**Assistant** · `56.15` · 2026-12-31 05:40:47.897Z

> I think your original Promptfoo work highlights an important distinction we haven't explicitly captured yet.
>
> **We need to be able to inject dependencies at multiple depths.**
>
> | Dependency | What an eval could supply |
> |---|---|
> | Model | Live OpenAI or scripted responses |
> | Tools | Real handlers or canned results |
> | Tool dependencies | Synthetic, stateful application services |
> | Storage | Isolated database per trial |
> | Clock | Controlled time for retries and scheduled work |
> | Identity | Synthetic users with different permissions |
>
> The third one is particularly interesting. That's exactly what your Promptfoo implementation (`~/Developer/vantage/vantage-mcp-server/evals/_lib/buildAiSdkTools.ts:26`) does.
>
> Imagine a Fridgedoor eval.
>
> > Add milk and eggs to my grocery list if they're missing.
>
> We initialize a synthetic household with milk already on the list. We run a live model through the real agent loop, real permissions and real tool handlers. Only the grocery service is fake.
>
> We can then assert that eggs were added, milk wasn't added again, and the agent accurately described what happened.
>
> Blood has an interesting constraint here. [Stored functions cannot carry ambient service dependencies](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L29-L47). That could influence how we design tool registration.
>
> I've recorded this in [Eval dependencies](../../../docs/explorations/eval-dependencies.md) and added two implementation questions.
>
> **The principle I'd propose is that every external dependency should be independently replaceable through normal application wiring.**
>
> Oil shouldn't even need to know it's running inside an eval.

## Run 57

**User** · `57.1` · 2026-12-31 05:42:39.620Z

> Yes I agree. I also learned Pi has a faux model it can inject. The other thread you talked to explained how it was testing pi-durable and the MCP and ideas by injecting the faux model

**Assistant update** · `57.2` · 2026-12-31 05:42:41.376Z

> I’ll check how the other thread used Pi’s faux model, then record the DI principle and what that example teaches us about testing Oil.

**Assistant update** · `57.13` · 2026-12-31 05:43:17.473Z

> Pi’s faux provider can inspect the actual conversation before it replies. That gives us a useful check for Oil’s lost-receipt scenario. After a restart, the script can verify what evidence the model received before it says the grocery write succeeded.

**Assistant** · `57.16` · 2026-12-31 05:43:55.517Z

> I revisited Implementing a Persistent Household Agent (`local-thread:fridgedoor`) and looked at [Pi’s faux provider](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/ai/src/providers/faux.ts).
>
> One particularly useful feature is that the faux model can **inspect the conversation before deciding how to respond**.
>
> That gives Oil three interesting testing configurations.
>
> | Model | Tool backend | What we're testing |
> |---|---|---|
> | Faux | Synthetic | Agent loop and runtime behavior |
> | Faux | Real, isolated | Full integration, permissions and recovery |
> | Real | Synthetic | Model reasoning and tool selection |
>
> I especially like deliberately injecting a misbehaving model. Give a child an agent with full access, force the model to request a chore deletion, and verify the authorization layer prevents it.
>
> We could develop a substantial portion of Oil without spending anything on inference.
>
> I've recorded [D18 — Independent dependency injection](../../../docs/decisions/dependency-injection.md) and expanded the [eval exploration](../../../docs/explorations/eval-dependencies.md) with Pi's approach and the crash recovery example.
>
> One thing I'd propose is **shipping a faux model as a first-party Oil testing utility**. It would implement the same model interface as OpenAI and give anyone building an agent with Oil this capability out of the box.

## Run 58

**User** · `58.1` · 2026-12-31 05:52:25.974Z

> Yes. So DI all the way down, faux model. Should we explore the eval harness a bit more before jumping back to the durable layer?

**Assistant update** · `58.2` · 2026-12-31 05:52:29.032Z

> I’ll record the first-party faux model decision and check whether any eval questions would change how we design durability.

**Assistant** · `58.9` · 2026-12-31 05:53:23.488Z

> Yes, but I'd keep it focused on **what an eval harness needs from Oil** before designing the harness itself.
>
> We've now locked in [D18 — Dependency injection](../../../docs/decisions/dependency-injection.md) and [D19 — First-party faux model](../../../docs/decisions/faux-model.md).
>
> I'd explore four remaining areas.
>
> | Area | Question |
> |---|---|
> | Scenarios | How do we define initial state, inputs and expected outcomes in Blood? |
> | Assertions | Can we inspect model requests, tool calls, application state and durable state? |
> | Fault injection | Can we deliberately introduce timeouts, crashes and interruptions at precise moments? |
> | Trials | Can we run the same scenario against different models with isolated state? |
>
> Scoring, reporting, dashboards and model comparisons can wait.
>
> The third one is particularly interesting because it feeds directly into our durability design. I've already recorded a [retry across a restart scenario](../../../docs/explorations/eval-dependencies.md#one-retry-across-a-restart).
>
> **I'd start with scenarios.**
>
> My initial instinct is that an eval should feel like writing a native Blood test, with Oil supplying reusable testing utilities. We could then build a dedicated eval runner around those same primitives for repeated live-model trials.
>
> How does that feel to you?

## Run 59

**User** · `59.1` · 2026-12-31 06:03:42.366Z

> Save for later, we need to discuss codemode

**Assistant update** · `59.2` · 2026-12-31 06:03:45.905Z

> I’ll save the eval questions for later and look at how Cloudflare’s Code Mode would fit Oil’s tool and permission boundaries.

**Run interrupt request** · 2026-12-31T06:03:52.645Z · completed

**Run interrupt result** · 2026-12-31T06:03:52.674Z · interrupted

## Run 60

**User** · `60.1` · 2026-12-31 06:04:09.783Z

> Sorry I meant save a note for later to discuss codemode. Well stay on evals

**Assistant update** · `60.2` · 2026-12-31 06:04:13.230Z

> I’ll leave a reminder about Code Mode and keep us on evals. I’ll use the grocery example to separate what a scenario describes from what each trial controls.

**Assistant** · `60.5` · 2026-12-31 06:04:34.322Z

> Saved [Code Mode for later](../../../docs/questions.md#building-the-first-model-and-tool-loop).
>
> Back to evals. I think we should explore **sharing scenarios between deterministic tests and live model evals.**
>
> Imagine defining a scenario once in Blood.
>
> - **Setup:** A household with milk on its grocery list.
> - **Prompt:** “Add milk and eggs if they're missing.”
> - **Assertions:** Eggs were added, milk wasn't duplicated.
>
> Then running that scenario in different ways.
>
> | Trial | Purpose |
> |---|---|
> | Faux model | Verify the agent infrastructure |
> | Live model | Evaluate reasoning and tool selection |
> | Live model × 20 | Measure reliability |
> | Multiple live models | Compare performance |
>
> Each trial gets a fresh, isolated environment. The scenario remains the same.
>
> We could also support trial-specific assertions, such as verifying the exact tool call sequence with a faux model.
>
> I've recorded this as an [open exploration](../../../docs/explorations/eval-dependencies.md#one-scenario-two-trials).
>
> **Do you envision evals being a first-class part of Oil itself, or a separate testing package built on top of Oil?** I'm leaning toward the latter, with Oil shipping the faux model and providing the necessary DI boundaries.

## Run 61

**User** · `61.1` · 2026-12-31 15:47:43.964Z

> I was thinking perhaps there was like Oil.Agent.Model and Oil.Eval.Something but I don’t actually know too much about namespaces in blood yet

**Assistant update** · `61.2` · 2026-12-31 15:47:53.774Z

> I’ll check how Blood handles namespaces and packages, then map your `Oil.Agent.Model` and `Oil.Eval` idea onto a concrete example.

**Assistant** · `61.9` · 2026-12-31 15:49:01.446Z

> Your intuition maps really well to Blood. It even has a first-party example of exactly this pattern in its MCP implementation.
>
> ## How namespaces work in Blood
>
> Blood uses lowercase namespaces, dotted paths and no import statements. You reference things by their qualified names.
>
> For example, Blood's [MCP testing package](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/mcp/testing/testing.blood) contains this declaration.
>
> ```blood
> namespace mcp.testing
>
> pub struct Pair {
>     pub client: mcp.client.Client
>     pub server: mcp.Session
> }
> ```
>
> Which gives developers these names.
>
> - `mcp.Session`
> - `mcp.client.Client`
> - `mcp.testing.Pair`
>
> Each is part of the same ecosystem, with independently declared package dependencies.
>
> ## What Oil could look like
>
> Following Blood's conventions, I'd imagine something like this.
>
> ```text
> oil
> ├── agent
> │   ├── Agent
> │   ├── Model
> │   ├── Tool
> │   └── Run
> ├── eval
> │   ├── Scenario
> │   ├── Trial
> │   ├── FauxModel
> │   └── Result
> └── ...
> ```
>
> Giving us names like `oil.agent.Model` and `oil.eval.Scenario`.
>
> An interesting distinction is that Blood supports both **namespaces and packages**. Namespaces organize how you reference things in code. Packages determine dependencies.
>
> We could have one repository, one workspace, and multiple first-party packages.
>
> ```text
> oil/
> ├── workspace.blood
> └── pkg/
>     └── oil/
>         ├── agent/
>         │   └── package.blood
>         └── eval/
>             └── package.blood
> ```
>
> Blood even supports [`test_deps`](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/packages.md), allowing applications to depend on the eval package exclusively for testing.
>
> ## My recommendation
>
> - `oil.agent` owns the runtime and its interfaces.
> - `oil.eval` depends on `oil.agent` and provides the evaluation framework.
> - Both are first-party and maintained together.
>
> This also gives us a useful architectural constraint. If we can't build `oil.eval` using the public interfaces of `oil.agent`, we may have missed a DI boundary.
>
> I've [recorded this exploration](../../../docs/explorations/eval-dependencies.md#where-would-evals-live). The names and layout are illustrative and haven't been compiled.
>
> Does that match what you were envisioning?

## Run 62

**User** · `62.1` · 2026-12-31 15:51:55.742Z

> Yeah that sounds like what I was envisioning

**Assistant update** · `62.2` · 2026-12-31 15:51:58.776Z

> I’ll record `oil.agent` and `oil.eval` as first-party packages in one workspace, with `oil.eval` using the runtime’s public interfaces. I’ll leave the exact types and directory layout open.

**Assistant** · `62.6` · 2026-12-31 15:52:37.297Z

> Locked in [D20 — Two first-party packages in one workspace](../../../docs/decisions/eval-package.md).
>
> - `oil.agent` owns the runtime and public interfaces.
> - `oil.eval` builds on those interfaces.
> - The runtime has no dependency on the eval framework.
>
> We'll leave exact types and directory structure for implementation.
>
> **Next, let's talk about scenario authoring.**
>
> I see two complementary approaches.
>
> - **Programmatic** — Write ordinary Blood tests with injected dependencies and assertions.
> - **Declarative** — Define a typed `oil.eval.Scenario` in Blood that describes the initial state, prompt and expected outcomes. The runner handles execution, repetition and model comparisons.
>
> I'm inclined to support both, with the declarative approach built on the programmatic primitives.
>
> How were you envisioning writing an eval?

## Run 63

**User** · `63.1` · 2026-12-31 17:23:11.946Z

> > I'd explore four remaining areas.
> >
> > | Area | Question |
> > | --- | --- |
> > | Scenarios | How do we define initial state, inputs and expected outcomes in Blood? |
> > | Assertions | Can we inspect model requests, tool calls, application state and durable state? |
> > | Fault injection | Can we deliberately introduce timeouts, crashes and interruptions at precise moments? |
> > | Trials | Can we run the same scenario against different models with isolated state? |
> >
> > Scoring, reporting, dashboards and model comparisons can wait.
> >
> > The third one is particularly interesting because it feeds directly into our durability design. I've already recorded a [retry across a restart scenario](../../../docs/explorations/eval-dependencies.md#one-retry-across-a-restart).
> * Scenarios - Agreed
> * Assertions - Agreed
> * Fault Injection - Agreed and I think this is the standout point. We can use DI to inject failures at every level, broken tool function, http layer, etc
> * Trials - Agreed

**Assistant update** · `63.2` · 2026-12-31 17:23:15.734Z

> I’ll record all four areas and use the grocery write to show how injecting a failure in the handler, HTTP client, or store tests a different recovery problem.

**Assistant update** · `63.8` · 2026-12-31 17:23:42.370Z

> Blood’s HTTP stub can fail before a request opens or partway through reading a response. I’ll record that distinction alongside a stronger test where the grocery service commits the write and a wrapper drops the reply. That lets us check what Oil can safely retry.

**Assistant** · `63.11` · 2026-12-31 17:24:26.345Z

> Locked in [D21 — Scenarios, assertions, fault injection and isolated trials](../../../docs/decisions/eval-harness.md).
>
> The fault injection piece is particularly compelling. Blood already has an [HTTP stub](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/http/client/stub.blood#L23-L44) supporting request failures and interrupted response streams. It even has [deterministic chaos tests](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/http/chaos_tests.blood#L1-L18).
>
> Imagine the failures we could inject through DI.
>
> | Layer | Injected failure |
> |---|---|
> | Model | Rate limit, malformed response, interrupted stream |
> | Tool | Broken implementation, invalid result |
> | MCP | Disconnection during execution |
> | HTTP | Timeout, 500, truncated response |
> | Application | Successful write with a lost receipt |
> | Storage | Failed transaction |
> | Clock | Deadline expires during a retry |
>
> One particularly interesting capability would be **composing failures**.
>
> The grocery service successfully writes, the HTTP response is lost, and then the agent crashes. Upon restart, we verify that Oil recovers without duplicating the write or claiming an outcome it cannot establish.
>
> That's where the eval harness becomes directly useful for designing durability.
>
> I think we've established enough architectural direction for evals to return to the durable layer. We can use these scenarios to challenge each durability decision as we make it.

## Run 64

**User** · `64.1` · 2026-12-31 17:25:47.748Z

> Just make a note of all those layers we can inject failures at

**Assistant update** · `64.2` · 2026-12-31 17:25:51.443Z

> I’ll add all seven layers and their example failures to the eval harness decision.

**Assistant** · `64.5` · 2026-12-31 17:26:01.643Z

> Added all seven layers with example failures to D21 — Fault injection by layer (`~/Developer/jer-k/oil/docs/decisions/eval-harness.md:14`).

## Run 65

**User** · `65.1` · 2026-12-31 17:27:23.948Z

> okay lets review our hierarchy

**Assistant update** · `65.2` · 2026-12-31 17:27:28.154Z

> I’ll check the architecture map against the decision log and walk through the hierarchy from the agent loop outward.

**Assistant** · `65.4` · 2026-12-31 17:27:32.940Z

> We've recorded **21 decisions and 103 tracked questions** so far. Here's where Oil stands.
>
> ## Current hierarchy
>
> ```text
> Oil
> │
> ├── oil.agent
> │   └── Agent
> │       ├── Lifetime
> │       │   ├── Conversation-scoped
> │       │   └── Long-lived
> │       ├── Long-term memory (optional)
> │       ├── Watch
> │       │
> │       ├── ... (undecided)
> │       │
> │       └── Agent loop
> │           ├── Model provider
> │           │   ├── OpenAI
> │           │   └── Faux model
> │           ├── Storage
> │           │   ├── Primary store
> │           │   └── Exporters[]
> │           ├── Tools
> │           │   ├── Native Blood functions
> │           │   ├── MCP
> │           │   └── Scripted fixtures
> │           ├── Permissions
> │           │   ├── Application authorization
> │           │   └── Agent permissions
> │           ├── Events
> │           │   ├── Durable events
> │           │   ├── Ephemeral events
> │           │   └── Observational subscribers
> │           └── Run control
> │               ├── Steering and follow-ups
> │               ├── Cancellation
> │               ├── Execution limits
> │               ├── Retry policies
> │               └── Suspension and resumption
> │
> └── oil.eval
>     ├── Scenarios
>     ├── Assertions
>     ├── Fault injection
>     └── Trials
> ```
>
> **Dependency injection applies throughout the hierarchy.** The faux model implements the agent's model interface, with its exact package placement still open.
>
> ## What's missing
>
> Working bottom-up, I think we've covered most of the immediate dependencies of the agent loop. The next substantial area is the gap between the loop and the agent itself.
>
> Something like this, provisionally.
>
> ```text
> Agent
> ├── Capabilities
> │   ├── Memory
> │   ├── Scheduling
> │   ├── Autonomy
> │   └── ...
> ├── Context management
> ├── Durable execution       ← Next area to explore
> │   ├── Run
> │   ├── Step
> │   ├── Checkpoint
> │   ├── Recovery
> │   ├── Idempotency
> │   └── Concurrency
> └── Agent loop
> ```
>
> None of those proposed durability components are locked in yet.
>
> ## Deferred discussions
>
> - Context management and compaction
> - Transactional outbox
> - Code Mode
> - Concurrent requests and pending approvals
> - Eval scoring and reporting
>
> ## Where I'd go next
>
> **Durable execution.** Specifically, understanding what a **run** is, what a **step** is, and what we need to persist to reconstruct either after a crash.
>
> That feels like the natural next layer above everything we've decided so far.
>
> [Architecture map](../../../docs/architecture.md) · [Decision log](../../../docs/decisions.md) · [Open questions](../../../docs/questions.md)

## Run 66

**User** · `66.1` · 2026-12-31 18:01:52.558Z

> Okay yes, lets explore durable execution

**Assistant update** · `66.2` · 2026-12-31 18:01:57.277Z

> I’ll trace one interrupted Fridgedoor request through Pi Durable’s recovery model and compare it with what Blood already provides. I’ll keep the first question narrow: what counts as a run, and what work inside it needs its own recovery record?

**Assistant update** · `66.10` · 2026-12-31 18:02:45.631Z

> Pi Durable has a recovery test where one tool finishes while another is still running. That’s a useful case for Oil because a single model response can leave us with two different recovery decisions. I’ll use it to explain the difference between a turn and a step.

**Assistant** · `66.13` · 2026-12-31 18:03:30.025Z

> I think the best way to understand durable execution is to start with **what happens when the process disappears halfway through an agent loop.**
>
> Imagine sending Fridgedoor this message.
>
> > Add milk to our shopping list and tell me when soccer starts.
>
> The model requests two tools. One succeeds, the other times out, and then the process crashes.
>
> ## What is a run?
>
> I'd propose the following vocabulary for Oil.
>
> | Concept | Responsibility |
> |---|---|
> | **Thread** | The ongoing conversation |
> | **Run** | The work undertaken to fulfill a request |
> | **Turn** | One model response and its associated tool calls |
> | **Step** | An independently recoverable operation |
> | **Attempt** | One execution of a step, including retries |
>
> Our example would look like this.
>
> ```text
> Thread
> └── Run
>     ├── Turn 1
>     │   ├── Step: Model call          ✓ Completed
>     │   ├── Step: Add milk           ✓ Completed
>     │   └── Step: Calendar lookup
>     │       ├── Attempt 1            ✗ Timeout
>     │       └── Attempt 2            ◷ Scheduled
>     │
>     │        💥 Process dies
>     │
>     └── Turn 2
>         └── Step: Model call          ○ Pending
> ```
>
> When the process comes back, Oil should know that it already asked the model what to do, already added milk, and still owes the user a calendar lookup and a final response.
>
> The run survives the process.
>
> ## How Pi Durable approaches this
>
> Pi Durable has a particularly interesting implementation. Underneath its agent loop, it has a system of durable tasks, each with its own checkpoint.
>
> A generation task owns the individual tool tasks, waits for them to finish, and hands execution to the next generation.
>
> ```text
> Generation task
> ├── Tool task
> ├── Tool task
> └── Next generation task
> ```
>
> It even has a [recovery test](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/test/harness-tools-recovery.test.ts#L136-L198) that reopens SQLite while one tool has completed and another remains unfinished.
>
> [Pi Durable's terminology and architecture](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L94-L101)
>
> ## What Blood gives us
>
> Blood already provides:
>
> - [Scoped tasks](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/concurrency.md) for concurrent execution.
> - [SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97) for atomic persistence.
> - Dependency injection for replacing storage and execution dependencies.
> - Virtual time for testing retries and waits.
>
> I haven't found a built-in durable execution engine. That's the interesting piece we'd get to build ourselves.
>
> ## Our first decision
>
> I'd propose that **every model call and every individual tool call is a durable step**.
>
> This doesn't require us to expose a workflow API to application developers. The agent loop dynamically determines which steps exist as the model responds.
>
> We can decide how to persist and recover those steps afterward.
>
> I've recorded the [durable execution exploration](../../../docs/explorations/durable-execution.md), including the proposed terminology and crash scenario.
>
> How do you feel about that granularity?

## Run 67

**User** · `67.1` · 2026-12-31 18:10:28.640Z

> First, check on the OTEL ai attributes. I think there is prior art to what these things should be called. We'll eventually want to be emitting spans for each step

**Assistant update** · `67.2` · 2026-12-31 18:10:32.795Z

> I’ll check OpenTelemetry’s GenAI conventions for agent, model, and tool spans, then compare them with our proposed run, turn, step, and attempt vocabulary.

**Assistant update** · `67.16` · 2026-12-31 18:12:01.252Z

> OTel has names for agent invocations, inference, and tool execution. I found a proposal for run and step IDs, but those fields aren’t in the published registry. I’ll document where Oil can follow the standard and where it still needs its own recovery vocabulary.

**Assistant** · `67.21` · 2026-12-31 18:12:57.570Z

> There's definitely prior art here. OpenTelemetry has a dedicated [GenAI Semantic Conventions repository](https://github.com/open-telemetry/semantic-conventions-genai). The conventions are still in development, but they're a good foundation for our vocabulary.
>
> ## How our hierarchy maps to OTel
>
> | Our terminology | OTel convention |
> |---|---|
> | Agent | `gen_ai.agent.name`, `gen_ai.agent.id` where applicable |
> | Thread | `gen_ai.conversation.id` |
> | Run | `invoke_agent` operation |
> | Turn | No direct equivalent |
> | Model step | Inference operation, e.g. `chat` |
> | Tool step | `execute_tool` operation |
> | Attempt | No generic GenAI equivalent |
>
> Interestingly, OTel explicitly distinguishes `invoke_agent`, where the LLM determines control flow, from `invoke_workflow`, where the application determines control flow. That aligns with our earlier decision about the agent loop.
>
> [Agent conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/spans/gen_ai.invoke_agent.internal.md) · [Inference conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/spans/gen_ai.client.inference.md) · [Tool conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/spans/gen_ai.execute_tool.md)
>
> ## What our trace could look like
>
> Using our milk and soccer example.
>
> ```text
> invoke_agent fridgedoor
> ├── chat gpt-4o
> ├── execute_tool add_groceries
> ├── execute_tool lookup_calendar
> │   ├── HTTP attempt 1     ✗
> │   └── HTTP attempt 2     ✓
> └── chat gpt-4o
> ```
>
> The inference spans would carry attributes such as:
>
> ```text
> gen_ai.operation.name
> gen_ai.provider.name
> gen_ai.request.model
> gen_ai.response.model
> gen_ai.response.id
> gen_ai.usage.input_tokens
> gen_ai.usage.output_tokens
> gen_ai.conversation.id
> ```
>
> Tool spans would include `gen_ai.tool.name` and `gen_ai.tool.call.id` when supplied by the model.
>
> ## Where it gets interesting for durability
>
> There's actually an [open OTel proposal](https://github.com/open-telemetry/semantic-conventions-genai/issues/402) requesting exactly these attributes.
>
> - `gen_ai.agent.run_id`
> - `gen_ai.agent.step_id`
>
> They haven't been standardized yet. Until then, we could supply our own attributes.
>
> ```text
> oil.run.id
> oil.turn.index
> oil.step.id
> oil.attempt.number
> ```
>
> One important distinction is that OTel's latest development guidance treats automatic retries as part of a single logical operation span.
>
> That supports our distinction between a **step** and an **attempt**.
>
> A durable step might also survive a process restart. We could emit a new span when execution resumes, correlate it using the same durable step ID and link it to the previous span.
>
> ## Blood already supports OpenTelemetry
>
> Blood's [telemetry package](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/telemetry.md#L58-L69) includes tracing, span attributes, span links, sampling, OTLP exporters and even an in-memory exporter we could use in evals.
>
> ## My recommendation
>
> Keep our existing vocabulary, with one refinement.
>
> ```text
> Conversation (Thread)
> └── Run (Agent invocation)
>     └── Turn
>         └── Step (Logical operation)
>             ├── Inference
>             ├── Tool execution
>             └── ...
> ```
>
> Each step can have multiple attempts.
>
> I'd also establish the principle that **every step should be traceable, while durable execution remains completely independent of whether telemetry is enabled.**
>
> I've recorded the [OpenTelemetry exploration](../../../docs/explorations/genai-tracing.md) and added the outstanding questions about tracing across restarts.

## Run 68

**User** · `68.1` · 2026-12-31 18:25:41.948Z

> Yes, conversation, run, turn, and step all make sense

**Assistant update** · `68.2` · 2026-12-31 18:25:45.348Z

> I’ll record conversation → run → turn → step as Oil’s vocabulary and update the hierarchy. I’ll keep the recovery and tracing details open.

**Assistant** · `68.6` · 2026-12-31 18:26:28.732Z

> Locked in [D22 — Execution vocabulary](../../../docs/decisions/execution-vocabulary.md) and updated the architecture map.
>
> ```text
> Agent
> └── Conversation
>     └── Run
>         └── Turn
>             └── Step
>                 ├── Inference
>                 └── Tool execution
> ```
>
> Each step can have multiple attempts.
>
> **Next question — what should Oil persist after each step?**
>
> I think this is where we should explore the different approaches to durable execution. Checkpointing, event sourcing, and deterministic replay are all worth understanding before we choose a direction.

## Run 69

**User** · `69.1` · 2026-12-31 18:27:57.406Z

> Okay lets explore

**Assistant update** · `69.2` · 2026-12-31 18:28:00.649Z

> I’ll compare checkpointing, event sourcing, and deterministic replay using the same interrupted Fridgedoor run. I’ll check how Pi Durable and other runtimes handle it, then record what each approach would require from Oil.

**Assistant update** · `69.13` · 2026-12-31 18:29:02.957Z

> Pi Durable saves the model response and pending tool calls together, then records each tool’s intent before dispatch. That gives Oil a useful starting point. I also found that event sourcing and deterministic replay can work together, so I’ll separate what gets stored from how execution resumes.

**Assistant** · `69.16` · 2026-12-31 18:29:52.587Z

> Let's start with the three approaches using the same example so we can understand their differences.
>
> > Add milk to our shopping list and tell me when soccer starts.
>
> The model requests both tools. Adding milk succeeds, but the calendar lookup times out. Oil schedules a retry in ten minutes and then crashes.
>
> ```text
> Run
> └── Turn 1
>     ├── Inference         ✓
>     ├── Add milk          ✓
>     └── Calendar lookup   ⏳ Retry scheduled
>
>         💥 Process dies
> ```
>
> How does Oil know where to resume?
>
> ## 1. Checkpointing
>
> After each meaningful operation, we persist the current execution state.
>
> Our database might contain something like this.
>
> ```json
> {
>   "run": "run_123",
>   "turn": 1,
>   "status": "waiting",
>   "steps": [
>     {
>       "type": "inference",
>       "status": "completed",
>       "response": "response_123"
>     },
>     {
>       "type": "execute_tool",
>       "name": "add_groceries",
>       "status": "completed",
>       "receipt": "receipt_456"
>     },
>     {
>       "type": "execute_tool",
>       "name": "lookup_calendar",
>       "status": "retry_scheduled",
>       "attempts": 1,
>       "retry_at": "2026-12-31T18:10:00Z"
>     }
>   ]
> }
> ```
>
> When Oil restarts, it loads that state, finds the pending calendar lookup and resumes when appropriate.
>
> This is broadly how **Pi Durable** approaches recovery. It maintains durable state machines with explicit checkpoints. Interestingly, it also [commits the model response and pending tool calls together](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/generation.ts#L1223-L1250).
>
> **Advantage:** Straightforward recovery.
>
> **Cost:** A checkpoint alone doesn't necessarily explain everything that happened to reach the current state.
>
> ## 2. Event sourcing
>
> Instead of making the current state authoritative, we persist an ordered history of everything that changed.
>
> ```text
> 01  RunStarted
> 02  TurnStarted
> 03  InferenceCompleted
> 04  ToolRequested       add_groceries
> 05  ToolRequested       lookup_calendar
> 06  ToolStarted         add_groceries
> 07  ToolCompleted       add_groceries
> 08  ToolStarted         lookup_calendar
> 09  ToolFailed          lookup_calendar
> 10  RetryScheduled      lookup_calendar
>
>     💥 Process dies
> ```
>
> When Oil restarts, it reads these events and reconstructs the current state.
>
> Applying `ToolCompleted` to the reconstructed state doesn't execute the grocery tool again. It simply tells Oil that the operation already completed.
>
> This is particularly interesting given our previous discussions about events, observability and evals.
>
> We could potentially reconstruct what Oil knew at any point during a run.
>
> **Advantage:** Rich execution history, debugging and historical reconstruction.
>
> **Cost:** Event versioning, storage growth and increasingly expensive reconstruction unless we introduce snapshots.
>
> [Microsoft's event sourcing architecture guide](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
>
> ## 3. Deterministic replay
>
> This is the most interesting one conceptually, and probably the least intuitive.
>
> Imagine our agent loop looks something like this in pseudocode.
>
> ```typescript
> const response = await model.generate(messages)
>
> for (const call of response.toolCalls) {
>   const result = await executeTool(call)
>   messages.push(result)
> }
> ```
>
> With deterministic replay, the runtime can **start executing that code from the beginning again** after a crash.
>
> Except something clever happens.
>
> ```text
> model.generate()
>   → Return previously recorded response
>
> executeTool(add_groceries)
>   → Return previously recorded result
>
> executeTool(lookup_calendar)
>   → Restore recorded failure and pending retry
>
> retry deadline reached
>   → Actually execute calendar lookup
> ```
>
> The runtime intercepts operations and supplies their recorded outcomes until it encounters new work.
>
> The LLM itself doesn't need to be deterministic. Its previously recorded response is reused.
>
> This is how systems such as [Azure Durable Task](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-orchestrations) implement durable orchestrations.
>
> **Advantage:** Developers can write seemingly ordinary sequential code that survives process restarts.
>
> **Cost:** The coordinating code must remain deterministic and compatible with its recorded history. Randomness, time, external calls and code upgrades all require special consideration.
>
> ## Comparing the approaches
>
> | | Checkpointing | Event sourcing | Deterministic replay |
> |---|---|---|---|
> | Persists | Current state | Historical facts | Operation history and results |
> | Recovery | Load state | Reconstruct state | Re-execute coordinating code |
> | Historical inspection | Limited by retained data | Excellent | Depends on recorded history |
> | Implementation complexity | Lower | Moderate | Higher |
> | Code evolution | State migrations | Event compatibility | Replay compatibility |
>
> These approaches can also coexist. An event-sourced system can use checkpoints to accelerate recovery. Deterministic replay can use an event-sourced history.
>
> ## The problem none of them solve
>
> What happens if we move the crash slightly earlier?
>
> ```text
> Oil records intent to add milk
>           ↓
> Fridgedoor adds milk successfully
>           ↓
>        💥 CRASH
>           ↓
> Oil records successful result
> ```
>
> All three approaches have the same fundamental problem. Oil cannot establish whether the external operation succeeded from its local records alone.
>
> That's where idempotency, receipts and reconciliation come into play. I'd tackle those separately.
>
> ## My recommendation for Oil
>
> I'm leaning toward **checkpointing with a retained execution history**.
>
> ```text
> Primary storage
> ├── Conversation history
> ├── Current execution state
> │   ├── Run
> │   ├── Turn
> │   └── Steps
> └── Execution history
> ```
>
> Oil owns the agent loop, so we have the opportunity to make its execution state explicit. We also have a compelling reason to retain historical information for evals and debugging.
>
> Blood already provides [SQL transactions](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/pkg/sql/README.md#L88-L97), which could let us update the checkpoint and append historical records atomically.
>
> I've recorded this in the [recovery strategies exploration](../../../docs/explorations/recovery-strategies.md). Everything remains open for discussion.
>
> **Before we decide, I'm curious about your reaction to deterministic replay.** Given Blood's native DI, there's an interesting opportunity to explore implementing replay through wrapping service layers. That could be a particularly valuable learning exercise, even if we ultimately choose checkpointing.

## Run 70

**User** · `70.1` · 2026-12-31 18:56:20.278Z

> These 3 things are all separate? They kind of sound similar and remind me of Temporal (which makes a ton of sense, because thats what we're building towards).
>
> I think the path to explore that makes the most sense to me is a path in which we can build out a VCR functionality. Imagine
>
> `const response = await model.generate(messages, record: true)`
>
> Generates all the steps to durably recover in sqlite, but also those same steps are generated and persisted so can eval can be applied against them (say generate was done with Astra, we want to test against Luna)

**Assistant update** · `70.2` · 2026-12-31 18:56:23.591Z

> I’ll check how Temporal combines those ideas, then trace what Oil would need to record for both crash recovery and a fair Astra-to-Luna eval.

**Assistant update** · `70.8` · 2026-12-31 18:57:02.254Z

> Temporal uses event history and deterministic replay together. For Oil, the key distinction is what gets replayed. Recovery needs Astra’s saved decisions. A fresh Luna trial needs the same starting conditions and room to choose a different path. I’ll capture both uses in one recording proposal.

### Compaction 4

**2026-12-31T18:57:42.352Z** · `70.10` · Codex line 3350 · Adjacent input counts 189,177 → 30,772.

[Read the findings](README.md#what-changed-at-each-boundary) · [Inspect the record](compactions.json)

**Assistant** · `70.14` · 2026-12-31 18:58:00.757Z

> No, they're complementary. I think your Temporal intuition is spot on.
>
> Temporal actually combines these concepts.
>
> | Concept | Responsibility |
> |---|---|
> | Event sourcing | What happened? |
> | Checkpointing | Where are we now? |
> | Deterministic replay | How do we reconstruct execution from what happened? |
>
> Temporal maintains both [execution history and current state](https://github.com/temporalio/temporal/blob/main/docs/architecture/history-service.md), and [replays workflow code](https://docs.temporal.io/workflows#how-workflow-replay-works) using previously recorded results.
>
> ## What if Oil's execution history was also its VCR?
>
> I really like this direction. Imagine the following pseudocode.
>
> ```typescript
> const run = await agent.run(messages, {
>   model: Astra,
>   record: true,
> })
> ```
>
> Oil persists the execution into SQLite.
>
> ```text
> Run
> ├── Initial context
> ├── Turn 1
> │   ├── Model request
> │   ├── Model response
> │   ├── Tool request
> │   └── Tool result
> ├── Turn 2
> │   ├── Model request
> │   └── Model response
> └── Outcome
> ```
>
> Now we have multiple ways to consume that same recording.
>
> ```typescript
> // Resume interrupted execution
> await agent.resume(run.id)
>
> // Reproduce the original execution offline
> await eval.replay(run.id)
>
> // Evaluate another model
> await eval.run(run.id, { model: Luna })
>
> // Evaluate a particular inference
> await eval.step(run.id, 3, { model: Luna })
> ```
>
> I'd put `record` on the agent loop so it captures everything surrounding inference, including tool execution. Durable recovery would always persist the necessary execution state. Recording opts into retaining additional information for evals.
>
> ## Here's where DI becomes really interesting
>
> Suppose Astra receives the task *“Add milk and eggs if they're missing.”*
>
> Milk already exists.
>
> | Step | Astra | Luna |
> |---|---|---|
> | 1 | Read groceries | Read groceries |
> | 2 | Add eggs | Add eggs |
> | 3 | Respond | Read groceries to verify |
> | 4 | | Respond |
>
> A traditional VCR recording has no answer for Luna's second read. Returning the original response would give Luna stale data.
>
> But remember the stateful synthetic API you built for Promptfoo?
>
> **What if we could record the initial state of that dependency too?**
>
> Then we could inject a fresh copy into Luna's trial, let it independently solve the task, and evaluate the resulting state. No bias from Astra's decisions within the run.
>
> That gives us two complementary capabilities.
>
> - **Recorded interactions** for deterministic reproduction.
> - **Recorded starting state** for independent model evaluations.
>
> The latter is particularly compelling to me because it connects our durability, DI and eval designs.
>
> I've documented this in [Run recordings](../../../docs/explorations/run-recordings.md) as an exploration.
>
> The next question I'd explore is **whether recording and restoring state should itself be an optional capability of an injected dependency.** That could make this surprisingly elegant in Blood.

## Run 71

**User** · `71.1` · 2026-12-31 19:22:48.996Z

> Extrapolate

**Assistant update** · `71.2` · 2026-12-31 19:22:52.224Z

> I’ll trace how a dependency could save and restore its state, then test the idea against a local grocery service and a remote MCP tool. The difference should help clarify what Oil can promise.

**Assistant update** · `71.11` · 2026-12-31 19:23:26.091Z

> Your Promptfoo provider already creates a fresh mock account per trial. Fridgedoor adds a useful wrinkle. Two households can show the same grocery list but have different receipts for a previous write. That gives us a concrete way to tell whether the saved state is enough to reproduce a failure.

**Assistant** · `71.14` · 2026-12-31 19:24:00.801Z

> Imagine every dependency injected into Oil could optionally describe how to recreate itself at a particular point in time.
>
> That's where I think this gets interesting.
>
> ## 1. Recordable dependencies
>
> Consider Fridgedoor's grocery service. Using TypeScript-esque pseudocode for now, imagine its normal interface.
>
> ```typescript
> interface GroceryService {
>   list(): Grocery[]
>   add(item: Grocery): Receipt
>   remove(id: string): void
> }
> ```
>
> Now imagine an optional capability.
>
> ```typescript
> interface Recordable<T> {
>   capture(): Snapshot
>   fork(snapshot: Snapshot): T
> }
> ```
>
> Fridgedoor could supply an implementation of both.
>
> `capture()` saves the current state. `fork()` creates an independent, mutable instance initialized from that state.
>
> Blood's [services and layers](https://github.com/anomalyco/blood/blob/625d71bf7b6ad5b1fa9f9bbfedab346d34f6f8bb/docs/guide/effects.md#L11-L25) give us a foundation for supplying these implementations through DI. We'd need to design the recording capability ourselves.
>
> ## 2. Recording an execution
>
> ```typescript
> const run = await agent.run(messages, {
>   model: Astra,
>   record: true,
> })
> ```
>
> Before execution begins, Oil coordinates capturing the registered dependencies.
>
> ```text
> Recording
> ├── Conversation
> │   ├── Messages
> │   ├── Instructions
> │   └── Tool definitions
> ├── Dependencies
> │   ├── Groceries.snapshot
> │   ├── Calendar.snapshot
> │   ├── Permissions.snapshot
> │   └── Clock.snapshot
> └── Execution
>     ├── Turn 1
>     │   ├── Inference
>     │   └── Tool execution
>     └── Turn 2
>         └── Inference
> ```
>
> We now have both the execution history and a representation of the world in which that execution began.
>
> ## 3. Forking reality
>
> This is the part I find particularly compelling.
>
> ```typescript
> const recording = await oil.load(run.id)
>
> await eval.run(recording, {
>   models: [Astra, Luna, Codex],
>   trials: 10,
> })
> ```
>
> Each trial receives its own independent environment.
>
> ```text
>              Original snapshot
>                      │
>         ┌────────────┼────────────┐
>         ▼            ▼            ▼
>       Astra         Luna        Codex
>         │            │            │
>     Groceries    Groceries    Groceries
>     Calendar     Calendar     Calendar
>     Storage      Storage      Storage
> ```
>
> Each model can independently read, write, make mistakes, recover and complete the task.
>
> We can then assert against the resulting state.
>
> ```typescript
> expect(groceries.count("Milk")).toBe(1)
> expect(groceries.count("Eggs")).toBe(1)
> expect(calendar.modified()).toBe(false)
> ```
>
> Astra's execution becomes a useful reference. It doesn't dictate how Luna must solve the problem.
>
> ## 4. This is actually quite close to what you've already built
>
> I went back and looked at your Vantage implementation.
>
> Your MockAccount (`~/Developer/vantage/vantage-mcp-server/evals/_lib/mockAccount.ts`) already exposes `respond()` and optionally `state()`. Your Promptfoo provider (`~/Developer/vantage/vantage-mcp-server/evals/_lib/provider.ts:85`) creates a fresh account for every workflow evaluation.
>
> The extension we're discussing is essentially the ability to **derive that initial mock account from a previously recorded execution**, provided the application knows how to capture the relevant state.
>
> ## 5. Different dependencies need different strategies
>
> I wouldn't require every dependency to implement snapshots.
>
> | Dependency | Possible replay strategy |
> |---|---|
> | Model | Recorded response, faux model or live replacement |
> | SQLite database | Isolated database copy |
> | Grocery service | Stateful implementation initialized from a snapshot |
> | External HTTP API | VCR request/response matching |
> | Clock | Fixed or controllable clock |
> | Randomness | Seeded generator |
> | Email delivery | In-memory collection of outgoing emails |
> | Third-party MCP | Recorded interactions or an isolated server |
>
> An external API remains a limitation. Oil can't discover the complete underlying state of a service simply by observing its requests.
>
> ## 6. Now combine this with fault injection
>
> Imagine discovering a production failure where Astra added groceries twice following a timeout.
>
> You could turn that recording into a regression test.
>
> ```typescript
> await eval.run(recording, {
>   model: Luna,
>
>   faults: [
>     groceries.add
>       .afterCommit()
>       .throw(Timeout)
>       .once()
>   ],
> })
> ```
>
> Then ask several independent questions.
>
> - Does Astra reproduce the failure?
> - Does Luna handle it differently?
> - Does a change to Oil's retry policy fix it?
> - Does restarting the agent between attempts change the outcome?
>
> All against the same starting conditions.
>
> ## 7. Where this could eventually go
>
> If we also supported snapshots at intermediate execution boundaries, we could explore **branching execution**.
>
> ```text
> Run
>  ├── Turn 1
>  ├── Turn 2
>  ├── Turn 3
>  │    ├── Continue with Astra
>  │    ├── Continue with Luna
>  │    ├── Continue with different instructions
>  │    └── Continue with an injected failure
>  └── ...
> ```
>
> That would let us isolate individual decisions while explicitly distinguishing continuation evals from whole-task evals.
>
> Intermediate snapshots introduce considerable complexity, particularly when external systems are involved. I'd leave those for later.
>
> ---
>
> **My architectural recommendation** is that we explore recording and forking as optional capabilities supplied by the application through DI. Oil coordinates their lifecycle, and the application owns the meaning of its state.
>
> I'd also distinguish two operations very carefully.
>
> - **Resume** continues an existing execution against its current world.
> - **Fork** creates a new execution against an isolated copy of a previous world.
>
> That distinction could become foundational to both our durable execution layer and our eval harness.
>
> I've added this exploration and the open questions to [Run recordings](../../../docs/explorations/run-recordings.md). Nothing is locked in yet.

## Run 72

**User** · `72.1` · 2026-12-31 19:50:27.660Z

> Hmm let’s take a step back. What I’m thinking might actually be more of an exporter. The durable layer needs a way to record its state into SQLite. There cpuod he a built in exporter for evals that exports the state in the same manner and then we have a way to load that state from files, not from delete

**Assistant update** · `72.2` · 2026-12-31 19:50:30.848Z

> I’ll check how Oil’s storage decision describes exporters and trace what a file-based eval would need from SQLite. I’m reading “delete” as “SQLite” here.

**Assistant** · `72.7` · 2026-12-31 19:51:06.628Z

> Ah, yes. I was overcomplicating this. We've already designed the extension point in [D08 — Storage](../../../docs/decisions/storage.md).
>
> ```text
>            Agent Loop
>                │
>          Durable Storage
>                │
>         ┌──────┴────────┐
>         ▼               ▼
>      Primary         Exporters
>      SQLite          ├── Postgres
>                      └── Eval Files
> ```
>
> The durable layer already knows how to represent the execution state. The eval exporter serializes those same records into a portable format.
>
> Hypothetically:
>
> ```typescript
> const agent = new Agent({
>   storage: {
>     primary: SQLite("agent.db"),
>     exporters: [
>       Oil.Eval.FileExporter("./recordings")
>     ]
>   }
> })
> ```
>
> Which produces something like:
>
> ```text
> recordings/
>   run-abc123.json
>   run-def456.json
>   run-ghi789.json
> ```
>
> Then, completely independently of the original database:
>
> ```typescript
> const recording = Oil.Eval.load("recordings/run-abc123.json")
>
> await Oil.Eval.run(recording, {
>   model: Luna
> })
> ```
>
> You could check these files into Git, share them with another developer, run them in CI, or build a regression suite from real agent interactions.
>
> The limitation around unrecorded tool responses still exists, but we can address that separately through DI when necessary.
>
> ## One particularly interesting implication
>
> If our durable layer retains sufficient execution history, we might not even need `record: true`.
>
> Imagine an agent does something unexpected on Tuesday. On Friday, you decide you want to turn that interaction into an eval.
>
> ```typescript
> await Oil.Eval.export(runId, "./evals/regression.json")
> ```
>
> That gives us two ways to use the same exporter.
>
> - **Automatic** — export every run as it happens.
> - **On demand** — export an existing run from durable storage.
>
> I'd favor supporting both. This also gives us a concrete requirement to consider as we design durable storage. **Can we reconstruct the execution history of a completed run?**
>
> I've updated the [recording exploration](../../../docs/explorations/run-recordings.md) to reflect this direction and moved dependency snapshots into a separate, optional consideration.

## Run 73

**User** · `73.1` · 2026-12-31 20:11:23.509Z

> Yeah we probably don’t need record: true. The exporter does it all

**Assistant update** · `73.2` · 2026-12-31 20:11:25.934Z

> I’ll record that as the design decision. Configuring the eval exporter enables recording, and the agent loop stays unaware of it. I’ll also check the notes for any lingering `record: true` examples.

**Assistant** · `73.6` · 2026-12-31 20:12:02.033Z

> Locked in as [D23 — Configure eval recording through the exporter](../../../docs/decisions/eval-exporter.md).
>
> - No `record: true` flag.
> - The primary store owns durability and recovery.
> - The eval exporter produces portable recordings.
> - `oil.eval` loads recordings independently of the original database.
>
> That brings us back to durable execution with a useful design constraint.
>
> **How much execution history should the primary store retain?** If we retain enough, we get retrospective eval exports almost for free.

## Run 74

**User** · `74.1` · 2026-12-31 20:12:50.707Z

> Yes, we should store everything we need. What circling back on your 3 original approaches, what do you suggest?

**Assistant update** · `74.2` · 2026-12-31 20:12:53.740Z

> I’ll revisit the three approaches against the new requirement that a completed run can become an eval later. I’ll record the retention decision separately from my recommendation for recovery.

**Assistant** · `74.6` · 2026-12-31 20:13:36.735Z

> I'd recommend a **hybrid of checkpointing and execution history**, leaving deterministic replay for later.
>
> Our eval discussion has actually made this decision clearer.
>
> ## The three approaches revisited
>
> | Approach | Recommendation | Why |
> |---|---|---|
> | Checkpointing | Adopt | Efficient recovery from interruptions |
> | Event sourcing | Borrow the append-only history | Enables inspection, debugging and retrospective evals |
> | Deterministic replay | Defer | Introduces significant complexity around code changes and determinism |
>
> ## What this looks like in Oil
>
> Imagine two logical representations in our primary store.
>
> ### Execution history
>
> An append-only record of what happened.
>
> ```text
> 01  Run started
> 02  Model inference started
> 03  Model requested groceries and calendar
> 04  Grocery tool started
> 05  Grocery tool completed
> 06  Calendar tool started
> 07  Calendar tool timed out
> 08  Retry scheduled for 6:10 pm
> ```
>
> ### Checkpoint
>
> The current state of execution.
>
> ```text
> Run
>   Status: Waiting
>   Turn: 1
>
>   Steps
>     Inference     Completed
>     Groceries     Completed → result #05
>     Calendar      Waiting
>       Attempts:   1
>       Retry at:   6:10 pm
> ```
>
> Both are updated in the **same database transaction** whenever a durable transition occurs. The checkpoint can reference historical records to avoid duplicating payloads.
>
> If the process dies, Oil loads the checkpoint and immediately knows what remains.
>
> If we want to evaluate the run six months later, the exporter reads the retained execution history.
>
> ## Why stop short of full event sourcing?
>
> Full event sourcing would make the history authoritative. We would need to guarantee that we could reconstruct the entire execution state by applying those events from the beginning.
>
> That's an interesting capability, especially for time travel and branching. I don't think we need to commit to that guarantee yet.
>
> ## Why defer deterministic replay?
>
> Temporal needs to recover arbitrary user-written workflow code. Oil has a much narrower problem because **we own the agent loop**.
>
> We already know the operations that can occur within it. We can explicitly represent their progress.
>
> If we eventually support user-defined durable functions with multiple internal steps, I'd revisit Temporal-style replay then.
>
> ---
>
> I've recorded [D24 — Retain enough run history to export an eval later](../../../docs/decisions/run-history.md) and updated the [recovery proposal](../../../docs/explorations/recovery-strategies.md).
>
> My recommendation boils down to three principles.
>
> - **Checkpoints tell us what to do next.**
> - **History tells us how we got here.**
> - **Exporters let us reuse that history elsewhere.**

## Run 75

**User** · `75.1` · 2026-12-31 21:37:45.521Z

> Hmm, explain the what to do next in the checkpoint?

**Assistant** · `75.2` · 2026-12-31 21:37:50.085Z

> I think “what to do next” is slightly misleading. The checkpoint describes **where the agent loop was interrupted**.
>
> Consider a very simplified agent loop.
>
> ```typescript
> while (true) {
>   const response = await model.generate(messages)
>
>   if (!response.toolCalls.length) {
>     return response
>   }
>
>   for (const call of response.toolCalls) {
>     const result = await executeTool(call)
>     messages.push(result)
>   }
> }
> ```
>
> There are several places where the process could die.
>
> ```typescript
> while (true) {
>   // A
>   const response = await model.generate(messages)
>   // B
>
>   if (!response.toolCalls.length) {
>     return response
>   }
>
>   for (const call of response.toolCalls) {
>     // C
>     const result = await executeTool(call)
>     // D
>     messages.push(result)
>   }
> }
> ```
>
> Normally, the process's memory and call stack keep track of where we are. When the process dies, we lose that information.
>
> A checkpoint makes that progress durable.
>
> ## An example
>
> The model requests three tools.
>
> ```text
> get_calendar()
> get_groceries()
> get_recipes()
> ```
>
> We execute two successfully and then the process dies.
>
> The checkpoint might look like this.
>
> ```json
> {
>   "runId": "run_123",
>   "turn": 1,
>   "status": "executing_tools",
>   "steps": [
>     { "id": "step_1", "status": "completed" },
>     { "id": "step_2", "status": "completed" },
>     { "id": "step_3", "status": "pending" }
>   ]
> }
> ```
>
> When Oil restarts, the agent loop can determine that it needs to execute `get_recipes()`, collect all three results and call the model again.
>
> The model still decides what the agent does after that.
>
> ## But here's where I'd challenge my own recommendation
>
> If we're already persisting every turn, step and attempt for our execution history, we might already have everything necessary to determine where we are.
>
> Imagine these tables.
>
> ```text
> conversations
> runs
> turns
> steps
> attempts
> ```
>
> Each record has its own execution status.
>
> We could simply load the active run, its unfinished turn and its outstanding steps.
>
> **Do we actually need a separate checkpoint at all?**
>
> The persisted execution records themselves could serve as the checkpoint. We could retain the history of attempts for evals and debugging while querying the current execution state directly for recovery.
>
> I think that's worth exploring before we introduce another storage abstraction.

## Run 76

**User** · `76.1` · 2026-12-31 21:39:20.900Z

> Yeah if we have all the events, everything is already recorded. Rebuilding the conversation from the events should tell us what we need

**Assistant update** · `76.2` · 2026-12-31 21:39:22.971Z

> I’ll update the recovery notes to follow that idea through the interrupted calendar lookup. The key check is whether the saved events can rebuild both the conversation and the outstanding work without a separate checkpoint.

**Assistant** · `76.7` · 2026-12-31 21:40:17.474Z

> Exactly. We've arrived at **event sourcing**, the second of our three original approaches.
>
> One event history gives us multiple representations of the same execution.
>
> ```text
>                  Event History
>                       │
>           ┌───────────┼───────────┐
>           ▼           ▼           ▼
>      Conversation  Run State    Eval Export
> ```
>
> The distinction I'd make is that rebuilding the conversation gives us what the model needs, while rebuilding the run state gives us what the runtime needs.
>
> For example, consider these events.
>
> ```text
> UserMessageReceived
> ModelResponseReceived
> ToolRequested
> ToolExecutionStarted
> ToolExecutionFailed
> RetryScheduled
> ```
>
> From those events, we can independently derive:
>
> - **Conversation** — the user's message and the assistant's tool request.
> - **Run state** — one failed attempt and a pending retry.
> - **Eval** — the complete sequence of interactions, including the failure.
>
> No separate checkpoint necessary.
>
> If rebuilding a long-lived agent's history eventually becomes expensive, we can introduce snapshots as a performance optimization. We should always be able to delete those snapshots and reconstruct everything from the underlying events.
>
> I've recorded this as [D25 — Rebuild conversation and run state from committed events](../../../docs/decisions/event-recovery.md).
>
> I think our next architectural question is **what constitutes a durable event?** Specifically, what must we persist before and after each model inference and tool execution to make this guarantee possible?

## Run 77

**User** · `77.1` · 2026-12-31 21:43:51.277Z

> The other piece that we need to include a note about in our history is compaction

**Assistant update** · `77.2` · 2026-12-31 21:43:54.697Z

> I’ll add a note on how compaction affects recovery and later evals, while leaving the compaction strategy open.

**Assistant** · `77.5` · 2026-12-31 21:44:12.872Z

> Added a [compaction note to execution history](../../../docs/decisions/run-history.md#compaction-in-the-event-history).
>
> Compaction itself should be a durable event containing:
>
> - Which entries were compacted.
> - The resulting summary or replacement content.
> - When the new context took effect.
>
> The original events remain available for recovery and evals. Restarting the agent should reuse the saved summary without invoking another model.
>
> The actual compaction strategy remains deferred for our deeper exploration.

## Run 78

**User** · `78.1` · 2026-12-31 21:44:51.918Z

> okay lets explore **what constitutes a durable event?**

**Assistant update** · `78.2` · 2026-12-31 21:44:53.778Z

> I’ll compare Oil’s existing commit rule with how Pi Durable and Temporal handle an interrupted tool call, then use that example to propose which events belong in history.

**Assistant update** · `78.8` · 2026-12-31 21:45:24.055Z

> Pi Durable saves the final tool arguments before it calls the handler. That gives us a useful distinction for Oil. A model can request a write, Oil can prepare to send it, and the service can confirm it. Each leaves different evidence after a crash. I’ll use those three points to test the proposed rule.

**Assistant** · `78.11` · 2026-12-31 21:46:05.408Z

> We've already established **when** an event becomes durable in [D12](../../../docs/decisions/event-durability.md). It must be committed to the primary store.
>
> Now we're deciding **which events deserve to be durable**.
>
> I'd propose a simple rule.
>
> > If losing a fact would change how Oil recovers, what the model sees, or our ability to reproduce an execution for an eval, persist it.
>
> ## What other frameworks do
>
> Two interesting observations from the research.
>
> - **[Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/tool.ts#L210-L235)** persists the validated tool arguments and replay policy before executing a tool.
> - **[Temporal](https://docs.temporal.io/encyclopedia/retry-policies#event-history)** deliberately avoids filling workflow history with individual activity starts during retries. Oil has an additional reason to preserve individual attempts because we want to evaluate failures and recovery.
>
> ## Proposed durable events
>
> These are illustrative names. I'd group them by responsibility.
>
> | Category | Events |
> |---|---|
> | Conversation | `MessageReceived`, `ContextCompacted` |
> | Run | `RunStarted`, `RunCompleted`, `RunFailed` |
> | Model | `InferencePrepared`, `InferenceCompleted`, `InferenceFailed` |
> | Tool | `ToolExecutionPrepared`, `ToolExecutionCompleted`, `ToolExecutionFailed` |
> | Permissions | `ApprovalRequested`, `ApprovalGranted`, `ApprovalDenied`, `ToolBlocked` |
> | Run control | `SteeringReceived`, `FollowUpQueued`, `CancellationRequested`, `RunCancelled` |
> | Durability | `RunSuspended`, `RunResumed`, `RetryScheduled` |
> | Limits | `ExecutionLimitReached` |
>
> ## What about ephemeral events?
>
> | Event | Why ephemeral? |
> |---|---|
> | `TextDelta` | The completed response contains the text. |
> | `ThinkingDelta` | Primarily useful for live progress. |
> | `ToolProgress` | The completed result contains the outcome. |
> | `TokenStreamStarted` | Useful for observability and latency measurements. |
>
> ## The particularly interesting part — intent
>
> Imagine the user asks Fridgedoor to add milk.
>
> ```text
> MessageReceived
> RunStarted
> InferencePrepared
> InferenceCompleted        → requests add_grocery("Milk")
> ToolExecutionPrepared     → validated, authorized, attempt 1
> ToolExecutionCompleted    → receipt #123
> InferencePrepared
> InferenceCompleted        → "I've added milk."
> RunCompleted
> ```
>
> Why do we need `ToolExecutionPrepared` when `InferenceCompleted` already contains the requested tool call?
>
> Because of what we can infer after a crash.
>
> | Last persisted event | What we know |
> |---|---|
> | `InferenceCompleted` | The model requested the tool. Oil hasn't dispatched it yet. |
> | `ToolExecutionPrepared` | Oil authorized the attempt. The tool may have executed. |
> | `ToolExecutionCompleted` | Oil has the result. We can safely continue. |
>
> That middle state is where our lost receipt problem lives.
>
> ## One additional principle I'd suggest
>
> **Persist facts and derive state.**
>
> For example, we probably don't need `TurnStarted` and `TurnCompleted` events if we can reliably derive those boundaries from inference and tool events.
>
> Likewise, we can derive the number of remaining attempts, outstanding tools and current run status from existing records.
>
> This keeps our event history focused and avoids multiple representations of the same information getting out of sync.
>
> I've documented the [durable event exploration](../../../docs/explorations/durable-events.md).
>
> Before settling individual event types, I'd like to establish whether you agree with these three principles.
>
> - Persist everything required for recovery and retrospective evals.
> - Persist intent before external operations and outcomes afterward.
> - Derive state wherever the existing events provide sufficient information.

## Run 79

**User** · `79.1` · 2026-12-31 21:50:52.834Z

> Yeah I agree with all three.
>
> Also thinking about the event based approach and our exporters, this is starting to make a lot of sense as a consumer producer architecture. We don't have to go too deep here, but does Blood have anything interesting for that?

**Assistant update** · `79.2` · 2026-12-31 21:50:56.370Z

> I’ll record the three principles and check Blood’s source for producer–consumer primitives, especially how it handles a slow exporter.

**Assistant** · `79.11` · 2026-12-31 21:52:03.974Z

> Yes, Blood has some interesting primitives for this.
>
> ### 1. Channels
>
> Blood has a native [`std.sync.Channel<T>`](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/concurrency.md#L39-L49) supporting:
>
> - Multiple producers and consumers
> - Bounded and unbounded queues
> - Blocking and nonblocking sends
> - Backpressure
>
> ### 2. Background workers
>
> Interestingly, Blood's own [OpenTelemetry exporter](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/pkg/otel/http/README.md#L111-L139) already implements a producer-consumer pattern with batching, retries, background workers and graceful shutdown. Definitely something to study when we get there.
>
> ### 3. How I'd envision Oil
>
> ```text
>                 Agent Loop
>                 (Producer)
>                     │
>                     ▼
>              Durable Event Log
>                     │
>         ┌───────────┼───────────┐
>         ▼           ▼           ▼
>      Postgres     Eval Files    OTEL
>      Consumer     Consumer     Consumer
>      Event #37    Event #42    Event #41
> ```
>
> Each exporter maintains its own position in the event history. If PostgreSQL goes offline, the other exporters continue. When it reconnects, it picks up at event 38.
>
> Blood's channels could notify each consumer that new events are available. The durable event log remains the source of truth.
>
> This is conceptually quite similar to Kafka's consumer offsets, implemented locally using storage we already need.
>
> I've recorded all three agreed principles in [D26 — Persist intent and outcomes, derive state](../../../docs/decisions/durable-facts.md) and left a [producer-consumer exploration note](../../../docs/explorations/storage.md#exporters-as-independent-consumers) for later.

## Run 80

**User** · `80.1` · 2026-12-31 21:56:03.172Z

> Okay what else do we need to decide on for durable execution?

**Assistant update** · `80.2` · 2026-12-31 21:56:06.555Z

> I’ll check the open questions against the decisions we’ve already made and separate what’s worth discussing now from what can wait for implementation.

**Assistant** · `80.6` · 2026-12-31 21:56:31.922Z

> I think we're getting close to having the architectural principles settled for durable execution.
>
> ### What we've decided
>
> - Event sourcing as the recovery mechanism.
> - Conversation, run, turn and step hierarchy.
> - Persist intent before external operations and outcomes afterward.
> - Reconstruct state from durable events.
> - Preserve execution history for retrospective evals.
> - Record compaction events.
> - Durable cancellation, retries, execution limits and suspension.
>
> ### What remains
>
> I'd explore four more areas.
>
> | Area | Architectural question |
> |---|---|
> | **Idempotency and recovery** | How do we prevent duplicate external actions after a crash? |
> | **Concurrency and ownership** | What happens if two workers attempt to resume the same run? Can tools execute in parallel? |
> | **Runtime and host responsibilities** | Who executes work, manages wakeups and discovers interrupted runs? |
> | **Versioning** | What happens when we deploy new code while an agent is suspended? |
>
> The fourth is particularly interesting given our event sourcing decision. We need to be able to interpret historical events after the framework evolves.
>
> ### What can wait until implementation
>
> - Event schemas and naming conventions
> - Database schemas and transaction boundaries
> - Locking and coordination mechanisms
> - Exporter delivery guarantees
> - Snapshot performance optimizations
> - Serialization and migration strategies
>
> I've recorded the [remaining durable execution questions](../../../docs/questions.md#durable-execution-decisions).
>
> **I'd tackle idempotency next.** We've been circling the lost grocery receipt problem since practically the beginning of this project. I think we're finally in a position to discuss what guarantees Oil should provide and what guarantees must come from the tool implementer.

## Run 81

**User** · `81.1` · 2026-12-31 22:02:40.216Z

> Quick sidebar. How much of what we're doing do you think is novel versus just pulling from other examples? I'm not trying to make this all novel, but I'm just wondering if there's anything interesting that we're doing.

**Assistant update** · `81.2` · 2026-12-31 22:02:45.161Z

> I’ll check the closest examples I can find, especially frameworks that reuse production runs for evals. That’s where I’d look for what’s distinctive about Oil.

**Assistant** · `81.8` · 2026-12-31 22:03:12.368Z

> Honestly, I'd estimate **80–90% established patterns and 10–20% potentially interesting synthesis.** That's a subjective assessment, but I actually think that's a healthy place to be.
>
> I did some searching, and there's more prior art than I expected.
>
> | What we're building | Novelty | Existing examples |
> |---|---|---|
> | Agent loop | Established | Pi, AI SDK |
> | Event-sourced durable execution | Established | Temporal, LangGraph |
> | Composable agent capabilities | Established | Cloudflare Agents |
> | Dependency injection throughout | Established engineering pattern | Effect, Blood |
> | Recording and replaying agent interactions | Established | [AgentsKit](https://www.agentskit.io/docs/reference/recipes/replay-different-model) |
> | Fault injection for agent recovery | Emerging | [RecoveryBench](https://pypi.org/project/recoverybench/) |
> | Unified execution history for recovery and evals | Emerging | [Threads](https://github.com/useagenthq/threads) |
>
> ## The closest thing I found to Oil
>
> **[Threads](https://github.com/useagenthq/threads)** is remarkably close to what we've independently arrived at.
>
> It uses an append-only execution log for replay, crash recovery, branching and generating regression tests from real agent interactions.
>
> That was particularly interesting to discover because I considered our unified history approach one of our more distinctive ideas.
>
> ## What I find interesting about Oil
>
> ### 1. Evals as a foundational architectural concern
>
> We're designing the runtime around its ability to be evaluated from the beginning.
>
> Every architectural decision we've made around dependency injection, storage, tool execution and event history has been influenced by how we'll eventually test it.
>
> ### 2. Evaluating the entire execution stack
>
> This is probably my favorite aspect.
>
> Imagine being able to run the same scenario while independently varying:
>
> - The model
> - The tool implementation
> - The MCP transport
> - The underlying HTTP service
> - The database
> - The clock
> - The point at which the process crashes
>
> Then determine whether a failure belongs to the model, framework or application.
>
> There's even a recent research paper, [Idempotency Is Not Recovery](https://arxiv.org/abs/2611.23353), investigating essentially our lost grocery receipt problem.
>
> ### 3. Blood as the implementation language
>
> I think this is potentially our most distinctive technical opportunity.
>
> Blood's native services, effects and layers could make dependency substitution, fault injection and capability composition feel unusually natural. We haven't demonstrated that yet, but it's a compelling hypothesis.
>
> ### 4. Long-lived agents as a first-class use case
>
> Fridgedoor forces us to confront problems that a coding assistant or conversational chatbot can often avoid. Months of accumulated state, changing household permissions, recurring responsibilities and approvals spanning deployments.
>
> That's an excellent forcing function for the framework.
>
> ---
>
> My overall assessment is that **Oil's most interesting opportunity is making durable agents exceptionally easy to test.**
>
> If someone could take a production failure, export it, reproduce it locally, inject failures at different architectural layers, swap models and verify the fix using ordinary Blood code, I'd consider that a genuinely compelling framework.
>
> And given our original mission of learning how these systems work, I find it encouraging that we've independently reasoned our way toward designs that other people are building and actively researching.

## Run 82

**User** · `82.1` · 2026-12-31 22:04:24.361Z

> Interesting. Let’s take a closer look at Threads and see what we can learn from it. again im not trying to make anything novel, just learen and mess with blood

**Assistant update** · `82.2` · 2026-12-31 22:04:26.301Z

> I’ll trace a run through Threads’ source and tests, focusing on how it saves events, recovers interrupted tools, and turns a real run into an eval. I’ll look for a small idea we can try in Blood later.

**Assistant update** · `82.15` · 2026-12-31 22:05:29.498Z

> I ran 46 focused Threads tests locally, and all passed. One case is especially relevant to Fridgedoor. Threads can recover a saved receipt and rebuild the missing result for the model without issuing the write again. I’ll check how that same recovery logic connects to its eval runner.

**Assistant** · `82.26` · 2026-12-31 22:06:57.687Z

> Threads is a really good project for us to study. I dug through its TypeScript implementation, including its recovery logic, event log and eval harness. I also ran **46 of its tests locally, all of which passed**, using scripted dependencies.
>
> There are five things I'd take away from it.
>
> ## 1. Recovery and evals share an implementation
>
> This is my favorite discovery.
>
> Threads' [eval runner](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/evals/rerun.ts#L165-L201) essentially does this:
>
> ```typescript
> // Simplified pseudocode
> const store = memoryStore()
>
> store.importLog(recording)
>
> const result = await resume(store, {
>   model: scriptedModel,
>   tools: recordedTools,
>   clock: fixedClock,
> })
> ```
>
> Its [recovery tests](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/conformance/recover.ts#L9-L69) use that same runner.
>
> This fits beautifully with our decisions around DI, event sourcing and the relationship between `oil.agent` and `oil.eval`.
>
> ## 2. They distinguish between tool calls and effects
>
> This is particularly relevant to our upcoming idempotency discussion.
>
> Threads classifies tools according to their external effects.
>
> | Classification | Meaning |
> |---|---|
> | `read_only` | Makes no external changes |
> | `idempotent` | The provider can deduplicate repeated requests |
> | `reconcilable` | The provider can tell us whether an operation succeeded |
> | `sandbox_local` | Effects are contained within the sandbox |
> | `unguarded` | No reliable automatic recovery mechanism |
>
> The [recovery implementation](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/settle.ts#L27-L149) uses this classification to decide what to do after an interruption.
>
> I think this deserves its own discussion for Oil.
>
> ## 3. Their event vocabulary is interesting
>
> Consider a successful external write.
>
> ```text
> tool_call
> permission_decision
> effect_begin
> effect_commit
> tool_result
> ```
>
> Now consider an interrupted external write.
>
> ```text
> tool_call
> permission_decision
> effect_begin
>
>      💥 Crash
>
> effect_unknown
> effect_resolved
> tool_result
> ```
>
> They explicitly represent uncertainty and its resolution in the event history.
>
> Even more interestingly, their [recovery logic](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/src/loop/recover.ts#L156-L242) can reconstruct a missing model-facing tool result from a committed effect without executing the tool again.
>
> ## 4. Their recovery tests are excellent learning material
>
> Here are some of the actual tests I ran.
>
> | Scenario | Observed recovery |
> |---|---|
> | Email committed, tool result missing | Reconstructed result without sending another email |
> | Payment interrupted within idempotency window | Retried once, zero additional charges |
> | Payment interrupted after idempotency window expired | Suspended |
> | Receipt lookup returned an inconclusive “not found” | Suspended |
> | Worker lost ownership immediately before dispatch | Prevented dispatch |
> | Crash after compaction summary was recorded | Reused summary without another model request |
>
> They independently count:
>
> - Tool dispatches
> - Receipt lookups
> - Actual external mutations
>
> That last distinction is something I particularly want to borrow. Two HTTP requests resulting in one external mutation can be perfectly correct behavior.
>
> ## 5. Their evals are portable files
>
> Their `saveCase()` functionality is remarkably similar to our proposed exporter.
>
> A saved case can contain:
>
> ```text
> refund-policy/
>   case.json
>   log.threads-ts.jsonl
>   expected.threads-ts.json
>   model.json
>   sandbox.json
>   stubs.json
>   artifacts/
> ```
>
> They also explicitly report whether a case is portable and why it might be impossible to reproduce offline. Their [round-trip tests](https://github.com/useagenthq/threads/blob/fb3092c6835c9aefc7b26b93262dd2a90a087e32/typescript/packages/core/test/evals/round-trip.test.ts#L25-L72) verify that a recorded interaction can run without any live model calls.
>
> ## What I'd like to try in Blood
>
> There's a small learning exercise here that doesn't even require an LLM or MCP server.
>
> Start with an event history ending immediately after `effect_begin`. Using Blood's native DI, supply three different grocery service implementations.
>
> - One that confirms the write succeeded.
> - One that proves the write never happened.
> - One that cannot determine what happened.
>
> Run the same recovery function against all three and inspect which events it appends.
>
> That would teach us quite a bit about Blood's services, layers, types, error handling and our event-sourcing design in a relatively small experiment.
>
> I've documented the [Threads exploration, source references, test results and reproduction instructions](../../../docs/explorations/threads.md). No additional architectural decisions made.
>
> **I'd suggest we explore their concept of effects next.** It feels like exactly the missing piece between our tool abstraction and durable execution.

## Run 83

**User** · `83.1` · 2027-01-01 01:33:28.636Z

> Let’s talk about effects!

**Assistant update** · `83.2` · 2027-01-01 01:33:32.985Z

> I’ll use Fridgedoor’s grocery write to separate two meanings of “effect” here, then look at what a Blood tool could tell Oil about recovering after a crash.

**Assistant update** · `83.9` · 2027-01-01 01:34:01.210Z

> Fridgedoor already has a useful example. Its grocery tool tells the model to retry with the same request ID and preserve the order of every item. Oil could take responsibility for remembering those details across a crash. I’ll document where I’d draw that line.

**Assistant** · `83.11` · 2027-01-01 01:34:32.261Z

> I think effects might be one of the most interesting abstractions we'll explore in Oil, especially given that Blood already has a language-level effect system.
>
> There are actually two related concepts here.
>
> ## 1. Effects in Blood
>
> Blood allows functions to declare the services they require and the ways they can fail.
>
> Illustrative Blood syntax:
>
> ```blood
> fn add_groceries(items: Items) -> Receipt
>     needs { GroceryService }
>     fails { GroceryError }
> ```
>
> The compiler understands that this function requires a grocery service. Through DI, we can supply a real implementation or a synthetic one.
>
> [Blood's effects documentation](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/effects.md#L3-L25) covers these mechanics.
>
> But there's another question the compiler can't answer for us.
>
> **What happens if this function executes twice?**
>
> ## 2. Effects in Oil
>
> An effect describes what an operation changes in the outside world.
>
> | Tool | Effect |
> |---|---|
> | `get_calendar` | Reads existing state |
> | `add_groceries` | Creates persistent records |
> | `delete_chore` | Removes persistent records |
> | `send_notification` | Delivers an external message |
> | `charge_card` | Transfers money |
>
> Each has different implications for recovery.
>
> ## 3. Fridgedoor already has an excellent example
>
> I looked at your existing MCP dinner tools (`~/Developer/jer-k/fridgedoor/apps/mcp/src/tools/dinners.ts:53`).
>
> You've already marked `dinners_commit_week_groceries` as idempotent. Your dinner planning skill (`~/Developer/jer-k/fridgedoor/apps/mcp/skills/plan-dinners/SKILL.md:11`) also instructs the model to preserve the original request ID and exact arguments when retrying.
>
> Under Oil, we could move that responsibility into the runtime.
>
> ```text
> Model requests grocery write
>     │
>     ├── Oil assigns operation ID
>     ├── Oil persists exact arguments
>     ├── Oil dispatches tool
>     │
>     💥 Crash
>     │
>     ├── Oil reconstructs operation
>     ├── Oil retries with original ID and arguments
>     └── Fridgedoor returns original receipt
> ```
>
> The model doesn't even need to know that recovery happened.
>
> ## 4. How should Oil represent effects?
>
> Threads uses an `effect_class` enum. I'm wondering whether we should model these as independent capabilities instead.
>
> Hypothetical pseudocode:
>
> ```typescript
> const addGroceries = Tool({
>   name: "add_groceries",
>   execute: addGroceriesHandler,
>
>   effects: {
>     readOnly: false,
>     idempotent: true,
>     reconcile: lookupGroceryReceipt,
>   }
> })
> ```
>
> Because a tool can support both idempotency and reconciliation.
>
> | Capability | Question it answers |
> |---|---|
> | Read-only | Does this operation modify external state? |
> | Idempotency | Can we safely repeat this operation? |
> | Reconciliation | Can we determine whether it already happened? |
>
> These are subtly different.
>
> Imagine the user cancels a run after a grocery write times out.
>
> - **Idempotency** allows us to repeat the request safely with respect to duplicates. However, if the original request never arrived, retrying would create groceries after cancellation.
> - **Reconciliation** could allow us to discover what happened without initiating another write.
>
> That's a meaningful distinction for a durable runtime.
>
> ## 5. One question I keep coming back to
>
> Should effects belong to **tools** or to **individual operations within tools**?
>
> Imagine a single tool called `plan_family_dinner` that:
>
> 1. Saves a meal plan.
> 2. Adds groceries.
> 3. Sends a notification.
>
> What happens if it crashes after adding groceries but before sending the notification?
>
> We've suddenly got three independently recoverable effects inside one tool call. This is also where Temporal-style durable execution starts becoming particularly relevant.
>
> I'd initially lean toward treating a tool as a single recovery boundary and leaving its internal consistency to the implementer. But I think this is worth discussing before we settle on anything.
>
> I've recorded the [tool effects exploration](../../../docs/explorations/tool-effects.md), including the relationship with Blood's native effect system.

## Run 84

**User** · `84.1` · 2027-01-01 17:45:05.809Z

> I don’t think we can prescribe anything to the way tools are written. An oil agent could connect to the Datadog MCP. If one of their tools in multi step, we have control over its inner workings

**Assistant update** · `84.2` · 2027-01-01 17:45:13.740Z

> I’ll record the tool call as Oil’s recovery boundary and use the Datadog MCP example to clarify what Oil can know when a third-party tool times out.

**Assistant** · `84.5` · 2027-01-01 17:45:42.374Z

> Exactly. **The tool call is our recovery boundary.** Whatever happens inside the tool belongs to its implementation.
>
> That applies equally to a native Blood function, Fridgedoor's MCP server or a third-party Datadog MCP server.
>
> Oil is responsible for:
>
> - Persisting the intent to execute a tool.
> - Recording the arguments and outcome.
> - Determining whether retrying is safe.
> - Preserving uncertainty when the outcome is unknown.
>
> This also means that **effect capabilities should be optional metadata that Oil understands about a tool.** A tool should work without implementing anything Oil-specific.
>
> | Available information | Recovery behavior |
> |---|---|
> | Known read-only | Eligible for retry under policy |
> | Known idempotent | Retry under the declared guarantees |
> | Reconciliation available | Investigate the original outcome |
> | Unknown | Preserve uncertainty and suspend automatic recovery |
>
> The interesting question now is **who supplies that metadata?**
>
> MCP already has `readOnlyHint` and `idempotentHint` annotations. We could also allow the application registering a tool to supply additional guarantees through configuration.
>
> I've recorded [D27 — Recover at the tool call boundary](../../../docs/decisions/tool-recovery.md). The metadata design remains open.

## Run 85

**User** · `85.1` · 2027-01-01 17:47:41.254Z

> Hmm I think the tool definition is authoritive, we don’t need to be messing around with that

### Compaction 5

**2027-01-01T17:47:41.490Z** · `85.2` · Codex line 4072 · Adjacent input counts 186,632 → 24,450.

T3 already shows `85.1` above. Codex logs it after this boundary, at line 4078.

[Read the findings](README.md#what-changed-at-each-boundary) · [Inspect the record](compactions.json)

**Assistant update** · `85.3` · 2027-01-01 17:47:43.514Z

> I’ll update Oil’s notes so the tool definition is the sole source of recovery guarantees and remove the proposed application overrides.

**Assistant** · `85.7` · 2027-01-01 17:48:15.531Z

> Agreed. **The tool definition is authoritative.** Oil consumes whatever recovery capabilities the tool declares.
>
> - Tool declares safe repetition → eligible for retry.
> - Tool declares no such capability → preserve uncertainty.
> - Application retry policies → control how often and when eligible retries happen.
>
> No metadata overrides or additional configuration layer.
>
> Recorded as [D28 — The tool definition is authoritative for recovery](../../../docs/decisions/tool-definitions.md).
>
> I think the next interesting question is **operation identity**. How does Oil distinguish retrying an interrupted grocery purchase from intentionally making the exact same purchase twice?

## Run 86

**User** · `86.1` · 2027-01-01 17:53:46.501Z

> Hmm we’re a bit in the weeds here, is this not covered in say the MCP spec? Or something along those lines? Isn’t this basically what the idemponent hint is for? There is a tool call id, wouldn’t we just check that and the hint?

**Assistant update** · `86.2` · 2027-01-01 17:53:49.459Z

> I’ll check how MCP defines `idempotentHint` and request IDs, especially whether a server is expected to recognize a retry after a disconnect.

**Assistant** · `86.8` · 2027-01-01 17:54:25.053Z

> Yes, I think we're overengineering this.
>
> The [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) defines `idempotentHint` precisely for this purpose. Repeating a call with identical arguments should cause no additional side effects.
>
> There is one distinction worth understanding. The model's tool call ID identifies the logical call within Oil. The [MCP request ID](https://modelcontextprotocol.io/specification/2026-07-28/basic) correlates requests and responses. Neither automatically provides server-side deduplication.
>
> But I think we have everything we need already.
>
> | Recorded state | Recovery |
> |---|---|
> | Tool call has a persisted result | Reuse it |
> | Interrupted and `readOnlyHint` | Retry |
> | Interrupted and `idempotentHint` | Retry with identical arguments |
> | Interrupted and neither | Preserve uncertainty |
>
> Assuming a trusted MCP server and our existing retry policies, that's sufficient.
>
> A new tool call ID represents a new invocation. An existing tool call ID represents work we're recovering.
>
> **I wouldn't introduce another operation identity abstraction until we encounter a concrete reason to.**
>
> I've [recorded the MCP findings](../../../docs/explorations/tool-effects.md#what-mcp-already-covers). I think we can move on to the next durable execution question.

## Run 87

**User** · `87.1` · 2027-01-01 17:55:14.398Z

> Yeah let’s move on

**Assistant update** · `87.2` · 2027-01-01 17:55:17.265Z

> I’ll record the retry rule we settled on, then move to what happens when two workers try to resume the same run.

**Assistant** · `87.7` · 2027-01-01 17:56:05.441Z

> Recorded [D29 — Retry the saved tool call](../../../docs/decisions/tool-call-identity.md).
>
> ## Next up — Ownership and concurrency
>
> Imagine Fridgedoor has a suspended run waiting to retry a calendar lookup at 6:10 pm.
>
> At 6:10 pm, two things happen simultaneously.
>
> - A scheduled timer wakes the run.
> - A newly started process discovers the overdue run during recovery.
>
> Both see identical persisted state. Both could resume the agent loop, call the model and send you an answer.
>
> My recommendation is **a single active owner per run**.
>
> - Only one worker can advance a run at a time.
> - Duplicate wakeups are harmless.
> - Ownership can transfer if a worker dies.
> - An old worker cannot advance the run after losing ownership.
>
> Threads has a similar [ownership check before dispatch](../../../docs/explorations/threads.md#follow-one-interrupted-write).
>
> I'd leave the mechanics of locks, leases and transactions for implementation.
>
> The more interesting architectural question is **should ownership be scoped to the run or the conversation?**
>
> For Fridgedoor, could the agent be planning Sunday's dinners while simultaneously answering your question about tomorrow's chores? Or should those always execute sequentially?

## Run 88

**User** · `88.1` · 2027-01-01 18:02:15.543Z

> I think you should explore how other run times handle this, but coming from Cloudflare and durable objects, the way it works is that a DO and thus the agent loop are single threaded. That resolves a whole class of issues you’re looking to solve right now

**Assistant update** · `88.2` · 2027-01-01 18:02:19.683Z

> I’ll check what Cloudflare serializes by default, what its agent runtime adds, and how Pi Durable and other runtimes handle a second message while the first is waiting on I/O.

**Assistant update** · `88.12` · 2027-01-01 18:03:13.486Z

> Pi Durable’s scheduler answers the duplicate-wakeup example directly. Startup and alarms can both call `resume()` on the same scheduler. Pi assumes one writer and makes repeated wakeups harmless. I’ll document that simpler model alongside the distinction Cloudflare makes between single-threaded execution and overlapping requests.

**Assistant** · `88.16` · 2027-01-01 18:04:02.144Z

> I think your Cloudflare intuition is the right direction. I was approaching this as a distributed worker coordination problem, and we can eliminate much of that complexity by adopting the **actor model**.
>
> ## How other runtimes handle this
>
> | Runtime | Concurrency model |
> |---|---|
> | [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/) | One globally addressable, single-threaded instance per identity. |
> | [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L1093) | Assumes a single writer per store. No cross-process locking. |
> | [Cloudflare Pi Harness](https://developers.cloudflare.com/agents/harnesses/pi/) | Queues new submissions while busy, with explicit steering support. |
> | [Restate](https://docs.restate.dev/harness/agents) | One exclusive writer per conversation, with concurrent read-only handlers. |
> | [Microsoft Orleans](https://learn.microsoft.com/en-us/dotnet/orleans/grains/request-scheduling) | Single-threaded actors that process requests sequentially by default. |
>
> ### One subtlety with Durable Objects
>
> A DO is single-threaded, but another request can execute while you're awaiting an external API call. [Cloudflare explicitly documents this behavior.](https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/)
>
> That's actually desirable for an agent. We want to receive cancellation and steering messages while waiting for inference.
>
> ### Pi Durable is particularly interesting
>
> Looking at its [scheduler implementation](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/scheduler.ts#L310-L313), it serializes state transitions while allowing handlers to execute independently.
>
> Its `resume()` method is also [explicitly idempotent](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/src/harness/scheduler.ts#L529-L538). That addresses my earlier duplicate wakeup scenario directly.
>
> ## What I'd propose for Oil
>
> **Each agent is a single-threaded actor with one active agent loop.**
>
> - The host guarantees one live instance per agent.
> - The agent processes state transitions sequentially.
> - Incoming messages can steer, queue or cancel.
> - Independent tool executions can still happen in parallel.
> - Different agents can execute concurrently.
>
> Blood already has [channels and scoped tasks](https://github.com/anomalyco/blood/blob/ab9f45d74b656c5f5dc57f464c6d23fbb7a958ad/docs/guide/concurrency.md) that could support this locally.
>
> What's particularly appealing is how this fits our DI philosophy. We could have a local host that manages agent instances in a single process and eventually a Cloudflare host that delegates instance management to Durable Objects.
>
> The agent loop stays the same.
>
> I've [documented the runtime comparison](../../../docs/explorations/agent-concurrency.md) as a proposal. I'd happily leave distributed locks, leases and worker coordination out of Oil's core entirely.

## Run 89

**User** · `89.1` · 2027-01-01 18:05:53.019Z

> Yeah I agree, let’s lock that in. What’s next?

**Assistant update** · `89.2` · 2027-01-01 18:05:56.430Z

> I’ll record the single-actor decision and check which question it leaves open for the next layer.

**Assistant** · `89.5` · 2027-01-01 18:06:37.956Z

> Locked in [D30 — One active loop per agent](../../../docs/decisions/agent-concurrency.md).
>
> ## What's left in durable execution?
>
> | Area | Status |
> |---|---|
> | Execution vocabulary | ✅ Agreed |
> | Event-based recovery | ✅ Agreed |
> | Durable facts | ✅ Agreed |
> | Effects and retries | ✅ Agreed |
> | Actor model and ownership | ✅ Agreed |
> | Parallel tool execution | Next |
> | Host responsibilities | Open |
> | Upgrades and versioning | Open |
>
> ## Parallel tool execution
>
> Imagine the model requests three tools in a single response.
>
> - `getCalendar()`
> - `getChores()`
> - `getMealPlan()`
>
> There's no reason to wait for each to finish before starting the next.
>
> My initial recommendation would be:
>
> - Execute independent read-only tools concurrently.
> - Execute writes sequentially by default.
> - Persist results as they complete.
> - Present results to the model in their original request order.
> - Recover each tool independently after a crash.
>
> This also builds nicely on our existing tool definition and actor model decisions.
>
> I'd be interested in exploring how Pi, Cloudflare and Codex handle parallel tool execution before we settle this one.

## Run 90

**User** · `90.1` · 2027-01-01 18:12:57.114Z

> I think now is the time to visit codemode

**Assistant update** · `90.2` · 2027-01-01 18:12:59.875Z

> I’ll pick up the deferred Code Mode question and compare how Cloudflare, Pi Durable, and Codex handle tool calls inside generated code. I’ll focus on what Oil would need to see for permissions, recovery, and evals.

**Assistant update** · `90.30` · 2027-01-01 18:14:10.022Z

> I found a Blood-specific option worth exploring. BloodJS has an example that saves a JavaScript session while it’s waiting for approval, closes it, then restores it and supplies the answer. Pi and Cloudflare take a different route by rerunning the script with recorded tool results. I’ll document what each approach means for Oil.

**Assistant** · `90.35` · 2027-01-01 18:15:00.250Z

> This is a particularly good time to revisit Code Mode. It connects our discussions about parallel execution, context management, durability, replay and DI.
>
> And I found something very interesting in the Blood ecosystem.
>
> ## What Code Mode changes
>
> Imagine asking Fridgedoor:
>
> > Which evenings this week have both soccer and unfinished chores?
>
> Normally, the model requests two tools, receives both datasets and processes them itself.
>
> With Code Mode, the model could instead generate something like:
>
> ```javascript
> const [games, chores] = await Promise.all([
>   tools.soccerGames({ week }),
>   tools.unfinishedChores({ week })
> ])
>
> const nights = new Set(games.map(g => g.date))
>
> return chores.filter(c => nights.has(c.dueDate))
> ```
>
> The sandbox executes the code, and only the relevant chores enter the model's context.
>
> The model can express parallelism, conditionals, loops and data transformations within a single tool call.
>
> ## How other runtimes handle it
>
> | Runtime | Approach |
> |---|---|
> | [Cloudflare](https://developers.cloudflare.com/agents/tools/codemode/mcp/) | Sandboxed JavaScript, MCP connectors, durable approvals and replay. |
> | [Pi Durable](https://github.com/earendil-works/pi/blob/0c0e2bfd456dc135594e7dc67c9ac3ca90640d58/packages/durable/README.md#code-mode) | QuickJS sandbox, nested durable tool calls and deterministic replay. |
> | [Codex](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tools/src/tool_executor.rs#L18-L96) | Tools can be exposed directly, through Code Mode, or both. |
> | [OpenCode](https://github.com/anomalyco/opencode/blob/dev/packages/codemode/README.md) | A purpose-built interpreter for a JavaScript-like language. |
>
> Pi Durable is especially relevant. It journals individual tool results and replays the script after a restart, controlling randomness, time and result delivery order.
>
> Remember our earlier conversations about VCR? **This is a genuinely compelling use of replay.**
>
> ## What exists in Blood?
>
> Blood ships an early [sandboxed Lua interpreter](https://github.com/anomalyco/blood/blob/4590b3b9dba7efeabe9ea24cb996fe2e79b92153/pkg/lua/README.md).
>
> But there's also a third-party project called **[BloodJS](https://github.com/aperturerobotics/BloodJS)**, a JavaScript runtime written entirely in Blood.
>
> It supports:
>
> - JavaScript and type-stripped TypeScript.
> - Configurable execution and memory limits.
> - Asynchronous host functions.
> - An injectable `js.Host` layer.
> - **Serializable VM snapshots, including pending promises.**
>
> They even have an [example of suspending a script for human approval, saving it, closing the VM and restoring it later](https://github.com/aperturerobotics/BloodJS/blob/768986be38e6e01e772d55e0654719ca6b89b5bd/examples/session/session.blood#L50-L57).
>
> I haven't tested it yet, but the architectural fit is fascinating.
>
> ## How I envision this fitting into Oil
>
> ```text
> Agent
>   Agent Loop
>     Tools
>       Direct tool calls
>       Code Mode (optional)
>         JavaScript sandbox
>           Injected tool host
> ```
>
> Both paths would ultimately use the same tool execution machinery, including permissions, authorization, durable events, execution limits and eval dependencies.
>
> The model sees one Code Mode invocation. Oil can observe every nested tool call.
>
> This also gives us an interesting choice to explore later between Pi's deterministic replay approach and BloodJS's VM snapshots.
>
> I've [recorded the research and open questions](../../../docs/explorations/code-mode.md).
>
> **My first architectural question is whether Code Mode should be an optional agent capability.** Following our earlier discussions about Cloudflare's traits, an application could enable Code Mode and choose which tools are available directly, through code, or both.

## Run 91

**User** · `91.1` · 2027-01-01 18:22:31.773Z

> Let’s just make an opinionated bet, codemode is the future and it will be the only way oil does tool calls.
>
> I say this becuase I’ve had this thought about automations, which I think can be a first class primitive in oil. Imagine someone says ‘set up an automation to run every Sunday to do xyz’. The first time it runs, the model puts together and executes the codemode. After it finishes, it records the sequence. The next time it triggers, it sees the recorded sequence and reuses it, rather than building the whole sequence again.
>
> So codemode only, lock it. Let’s explore my automation idea a bit. I’m wondering what I’m missing, the idea sounds great in my head

**Assistant update** · `91.2` · 2027-01-01 18:22:34.927Z

> I’ll lock in Code Mode as Oil’s only model-facing tool path, then look at how other runtimes reuse successful scripts. I’ll use the Sunday automation to test what should carry forward and what needs to be fresh each week.

**Assistant update** · `91.10` · 2027-01-01 18:23:02.064Z

> Cloudflare already lets an application save a successful Code Mode script and run it with new inputs. The tricky part for Oil is deciding whether that script contains the whole instruction. If the model chose Tuesday after reading the calendar, the saved code might only say “Tuesday.” I’ll capture that failure case and a way to test for it with Oil’s evals.

**Assistant** · `91.15` · 2027-01-01 18:24:37.680Z

> Locked in [D31 — All tool calls go through Code Mode](../../../docs/decisions/code-mode.md). No direct tool calling, even for simple lookups.
>
> ## Automations
>
> I think there's something genuinely compelling here. You're describing an agent that can **turn a natural language instruction into reusable executable behavior.**
>
> Interestingly, Cloudflare already has a piece of this called [Snippets](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/#snippets). They allow applications to save successful Code Mode executions as parameterized programs. Your idea takes that further by associating them with recurring instructions and potentially eliminating subsequent inference entirely.
>
> Imagine:
>
> > Every Sunday, check next week's calendar for soccer nights with unfinished chores and send me a reminder if there are conflicts.
>
> | | First Sunday | Subsequent Sundays |
> |---|---|---|
> | Interpret instruction | LLM | — |
> | Generate program | LLM | — |
> | Execute program | Code Mode | Code Mode |
> | Retrieve current data | Tools | Tools |
> | Send reminder if necessary | Tools | Tools |
> | Record execution | Oil | Oil |
>
> Potentially zero tokens consumed after the first execution.
>
> ## What might we be missing?
>
> ### 1. The sequence versus the program
>
> This is the biggest distinction.
>
> Imagine the first Sunday has no conflicts. The recorded sequence contains two reads and zero notifications.
>
> The following Sunday has three conflicts.
>
> Replaying the sequence wouldn't work. Reusing the generated program, including its conditional logic, would.
>
> **We should persist the program itself.** Our existing event history records what happened during each execution.
>
> ### 2. Decisions made outside the program
>
> What if the model generates one script to retrieve the calendar, reasons about the results, and generates another script to send the reminder?
>
> We've lost the reasoning between those scripts.
>
> This suggests the model should know upfront that it's authoring an automation and produce a self-contained, reusable program.
>
> ### 3. Some automations will still require intelligence
>
> Consider Fridgedoor's dinner planning.
>
> | Operation | Requires inference? |
> |---|---|
> | Retrieve calendar | No |
> | Retrieve dietary preferences | No |
> | Retrieve previous meals | No |
> | Choose an interesting meal plan | Probably |
> | Request approval | No |
> | Add approved groceries | No |
>
> What if Code Mode itself had access to a model through an injected capability? The automation could invoke intelligence precisely where needed.
>
> ### 4. How do we know the program generalizes?
>
> This is where our eval harness becomes particularly interesting.
>
> Before promoting a generated program into an automation, Oil could execute it against synthetic scenarios using our existing DI architecture.
>
> - A week with no conflicts.
> - A week with multiple conflicts.
> - A week with changed permissions.
> - A calendar service failure.
>
> The same infrastructure we're designing for development could potentially validate agent-generated automations at runtime.
>
> ## The architecture I'm starting to envision
>
> An automation could become a first-class entity containing:
>
> - Original natural language instruction
> - Trigger or schedule
> - Versioned Code Mode program
> - Input parameters
> - Requester identity and permissions
> - Execution history
>
> Each trigger creates a fresh run using the saved program and current data. Interrupted executions use our existing durable recovery machinery.
>
> I've [documented this exploration](../../../docs/explorations/automations.md), leaving the automation design open.
>
> **The question I'd explore first is whether an automation should be able to invoke a model from within Code Mode.** That gives us a spectrum from entirely deterministic automations to ones that selectively delegate decisions to an LLM, all using the same execution primitive.

## Run 92

**User** · `92.1` · 2027-01-01 18:31:24.745Z

> I think we can leave automations alone for now. This was enough of a dive. Back to codemode. Blood Lua and bloodJS, both are interesting. Cloudflare has dynamic sandboxes. This needs to be a pluggable layer

**Assistant update** · `92.2` · 2027-01-01 18:31:28.074Z

> I’ll mark automations as deferred and record the Code Mode executor as a replaceable Blood dependency. I’ll also check what Lua, BloodJS, and Cloudflare can actually share, especially around language support and resuming a script.

**Assistant** · `92.8` · 2027-01-01 18:32:24.987Z

> Locked in [D32 — Make the Code Mode executor replaceable](../../../docs/decisions/code-mode-executor.md). Automations are deferred.
>
> This follows the same principle as our model and storage layers.
>
> ```text
> Code Mode
>   Executor (injected)
>     Blood Lua
>     BloodJS
>     Cloudflare Dynamic Workers
>     ...
>   Tool dispatch
>     Permissions
>     Execution limits
>     Durable events
>     Tool handlers
> ```
>
> Cloudflare actually has [an Executor interface](https://github.com/cloudflare/agents/blob/fbd9085aff570108904bda1c131216f8ab01bd2b/packages/codemode/src/executor-types.ts#L47-L61) for exactly this purpose.
>
> One interesting consequence is that **the executor also influences the instructions we give the model.** A Lua executor needs Lua examples, while BloodJS and Cloudflare need JavaScript examples.
>
> I'd suggest the executor owns:
>
> - Supported language and model-facing instructions.
> - Sandbox isolation and resource limits.
> - Program execution.
> - Communication with Oil's tool dispatcher.
>
> Oil retains ownership of permissions, durability, tool execution and evals.
>
> The next interesting question is **whether we standardize how executors recover interrupted scripts** or allow each executor to implement its own recovery strategy. BloodJS snapshots and Cloudflare's deterministic replay give us two very different approaches to explore.

## Run 93

**User** · `93.1` · 2027-01-01 18:36:37.624Z

> Okay let’s explore that a little bit but I think the deep dive can wait until we implement

**Assistant update** · `93.2` · 2027-01-01 18:36:42.773Z

> I’ll use one interrupted tool call to compare replay and snapshots, then record the design question and leave the implementation details open.

**Assistant** · `93.5` · 2027-01-01 18:37:02.446Z

> I think we can keep this fairly simple architecturally.
>
> Imagine the model generates this program:
>
> ```javascript
> const dinners = await tools.getDinners()
> const groceries = calculateGroceries(dinners)
> await tools.addGroceries(groceries)
> ```
>
> The last call requires human approval. The process shuts down overnight.
>
> ### Option A — Deterministic replay
>
> Cloudflare and Pi Durable take this approach.
>
> - Restart the script from the beginning.
> - Return the recorded dinner results.
> - Recalculate the groceries.
> - Verify the requested action matches the approved action.
> - Continue execution.
>
> ### Option B — VM snapshots
>
> BloodJS supports this approach.
>
> - Serialize the VM while waiting for approval.
> - Restore the VM the following morning.
> - Resume the pending call after authorization.
> - Continue execution.
>
> ### My recommendation
>
> **Standardize the recovery guarantees and let the executor choose the mechanism.**
>
> Oil owns the durable history, permissions, approval state and tool outcomes. The executor owns how it reconstructs the running program.
>
> This also means we could experiment with both approaches without redesigning the agent loop.
>
> The one caveat is that switching executors mid-run might be impossible. I'm comfortable accepting that limitation initially.
>
> I've [recorded the comparison](../../../docs/explorations/code-mode.md#resuming-a-script-after-approval) and deferred the implementation details.
>
> I'd consider that sufficient for now and move on to **host responsibilities**, which is largely about how Oil actually gets woken up to do work.

## Run 94

**User** · `94.1` · 2027-01-01 18:43:25.407Z

> Yeah I agree, let’s lock that in and move on to host responsibilities

**Assistant update** · `94.2` · 2027-01-01 18:43:28.991Z

> I’ll record the recovery guarantees, then use a missed calendar retry to separate what Oil needs to remember from what the host needs to do.

**Assistant** · `94.7` · 2027-01-01 18:44:31.862Z

> Locked in [D33 — Executor recovery guarantees](../../../docs/decisions/executor-recovery.md). Each executor chooses its recovery mechanism.
>
> ## Host responsibilities
>
> The host is the environment responsible for keeping Oil running. We've already established that it guarantees a single active instance per agent.
>
> I'd envision three potential hosts:
>
> | Host | Wakeup mechanism |
> |---|---|
> | Local Blood process | In-process timers and startup recovery |
> | Cloudflare Durable Object | Durable alarms |
> | Eval harness | Injected clock and simulated wakeups |
>
> ### What Pi Durable does
>
> Pi has a particularly elegant approach. Its harness exposes two pieces of information through `wake()`.
>
> - **`active`** — Whether work is currently running or runnable.
> - **`at`** — The earliest time sleeping work needs to resume.
>
> The host uses this information to arrange wakeups and calls `resume()` when appropriate. [Pi Durable source](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L164-L209).
>
> Cloudflare builds on this by maintaining a recovery heartbeat while work is active, scheduling an alarm for sleeping work and letting the object hibernate when idle. [Cloudflare Pi Harness](https://developers.cloudflare.com/agents/harnesses/pi/).
>
> ### What I'd propose for Oil
>
> | Oil owns | Host owns |
> |---|---|
> | Agent loop execution | Agent lifecycle |
> | Determining what work is due | Arranging wakeups |
> | Durable execution history | Routing incoming messages and signals |
> | Model and tool dispatch | Providing dependencies |
> | Recovery decisions | Ensuring a single active instance |
>
> This means Oil can remain completely unaware of whether it's running on a laptop or a Durable Object.
>
> The interesting failure scenario is when Oil persists a retry for 6:10 pm and crashes before registering the timer. The host needs some way to rediscover that work. Pi handles this with a fallback alarm.
>
> I've [recorded the exploration](../../../docs/explorations/host-responsibilities.md).
>
> **My inclination is to make hosting another pluggable layer and ship a first-party local host.** That would let us run Oil entirely in Blood with SQLite while leaving the door open for Cloudflare later.

## Run 95

**User** · `95.1` · 2027-01-01 18:48:47.937Z

> Yep we’re gonna build and test everything on my laptop and then probably deploy to Cloudflare later

**Assistant update** · `95.2` · 2027-01-01 18:48:52.428Z

> I’ll record the laptop as Oil’s first build and test environment, with a replaceable local host. I’ll keep Cloudflare as the likely later target and distinguish that from a deployment commitment.

**Assistant** · `95.6` · 2027-01-01 18:49:36.818Z

> Locked in [D34 — Build and test locally with a replaceable host](../../../docs/decisions/local-host.md).
>
> - **Initial host:** Native Blood process on your laptop.
> - **Initial storage:** SQLite.
> - **Future deployment:** Likely Cloudflare Durable Objects.
> - **Development:** No Cloudflare dependencies required.
>
> That leaves two outstanding durable execution topics:
>
> 1. **Tool ordering** — particularly parallel calls within Code Mode.
> 2. **Upgrades and versioning** — what happens when Oil resumes work after the underlying code, tools or schemas have changed?
>
> I'd tackle upgrades and versioning next. I suspect we can establish a sensible principle there and defer most of the complexity until implementation.

## Run 96

**User** · `96.1` · 2027-01-01 18:51:34.593Z

> Let’s knock out tool ordering since we already talked about that. Is there anything that needs to be done there?

### Compaction 6

**2027-01-01T18:51:34.874Z** · `96.2` · Codex line 4637 · Adjacent input counts 187,130 → 25,933.

T3 already shows `96.1` above. Codex logs it after this boundary, at line 4643.

[Read the findings](README.md#what-changed-at-each-boundary) · [Inspect the record](compactions.json)

**Assistant update** · `96.3` · 2027-01-01 18:51:38.670Z

> I’ll check what we already settled about Code Mode, tool calls, and recovery, then see whether ordering needs a separate decision.

**Assistant** · `96.8` · 2027-01-01 18:52:10.900Z

> I think we're covered by our existing decisions.
>
> - **D30:** One active agent loop. Independent tools can execute concurrently.
> - **D31:** Code Mode determines the sequence of tool calls.
> - **D33:** Recovery must preserve the order the script originally observed.
>
> The only remaining questions are implementation details around parallel execution and conflicting writes.
>
> I've clarified [D33](../../../docs/decisions/executor-recovery.md#parallel-calls-on-restart), recorded a restart test scenario, and moved those questions to implementation time.
>
> **Upgrades and versioning** is our last outstanding durable execution topic.

## Run 97

**User** · `97.1` · 2027-01-01 18:53:25.837Z

> Okay let’s talk about upgrades and versioning

**Assistant update** · `97.2` · 2027-01-01 18:53:28.157Z

> I’ll check what Oil already promises on restart and use a Fridgedoor approval to explore what can safely change across a deployment.

**Assistant update** · `97.8` · 2027-01-01 18:53:55.692Z

> Pi Durable makes a useful distinction here. A missing task definition can leave work blocked until it returns, while an incompatible Code Mode replay ends with an error. I’ll record how those two cases could play out in Oil.

**Assistant** · `97.11` · 2027-01-01 18:54:27.300Z

> I think Oil's event-based architecture actually simplifies this quite a bit.
>
> There are two distinct problems we need to solve.
>
> 1. **Can the new version understand what happened?** Storage and event schema compatibility.
> 2. **Can the new version safely continue what was happening?** Execution compatibility.
>
> ### What other runtimes do
>
> | Runtime | Approach |
> |---|---|
> | [Temporal](https://docs.temporal.io/best-practices/worker) | Can pin executions to the worker version that started them. |
> | [Pi Durable](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L267-L271) | Supports versioned tasks and migrations. Blocks work when definitions are missing or incompatible. |
> | [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/platform/known-issues/#code-updates) | Adopts new code against existing durable state. Applications must account for compatibility. |
>
> Pi Durable is particularly interesting. Its [Code Mode implementation](https://github.com/earendil-works/pi/blob/58ac65df2476a35430267a9d0c77fb9f9cb9a5a4/packages/durable/README.md#L475-L479) also detects changes to the sandbox fingerprint or Code Mode version and refuses incompatible replay.
>
> ### What this means for Oil
>
> Imagine Fridgedoor proposes adding groceries on Sunday, you deploy an update on Monday, and a parent approves on Tuesday.
>
> Here's how I'd want Oil to behave.
>
> | What changed | Behavior |
> |---|---|
> | System prompt | Continue using the saved proposal. |
> | Model provider | Use the new provider for future inference. |
> | Unrelated tool | Continue normally. |
> | Grocery tool removed | Block pending work. |
> | Grocery tool now replaces the entire list | Require a new proposal and approval. |
> | Incompatible Code Mode executor | Interrupt the script and preserve its history. |
> | Event schema | Read older events through compatible readers or migrations. |
>
> ### My recommendation
>
> **Oil should support upgrading in place.** I wouldn't introduce Temporal-style version pinning at this stage.
>
> - Version durable data formats.
> - Preserve historical events.
> - Resume compatible work automatically.
> - Surface incompatible work explicitly.
> - Never silently discard pending work during an upgrade.
>
> We can defer the actual migration mechanisms until implementation.
>
> I've recorded the [upgrade exploration](../../../docs/explorations/upgrades.md) as a proposal.
>
> The one question I'd like to discuss is **whether blocked work should automatically become runnable again when compatibility is restored.**
>
> Say you accidentally deploy Fridgedoor without its grocery tools, then fix it ten minutes later. I'd expect Oil to pick up where it left off automatically, provided the original approval and permissions are still valid.
>
> Does that match your thinking?

## Run 98

**User** · `98.1` · 2027-01-01 18:58:25.763Z

> Yeah that sounds good

**Assistant update** · `98.2` · 2027-01-01 18:58:28.934Z

> I’ll record the upgrade decision, including automatic resumption when a compatible tool returns and the original approval still applies. Then I’ll update the architecture map and handoff.

**Assistant** · `98.5` · 2027-01-01 18:59:12.185Z

> Locked in [D35 — Upgrade in place and resume compatible work automatically](../../../docs/decisions/upgrades.md).
>
> That wraps up our **durable execution layer**. All 35 decisions are documented, and the [architecture map](../../../docs/architecture.md) is up to date.
>
> I think we're ready to move up a layer and revisit **agent composition and traits**. We've now established enough of the underlying primitives to understand what those capabilities would actually build upon.

## Run 99

**User** · `99.1` · 2027-01-01 19:00:15.587Z

> Can you show the rundown of our hierarchy and give an idea of how much is left to cover?

**Assistant update** · `99.2` · 2027-01-01 19:00:19.831Z

> I’ll compare the architecture map with the open questions so you can see which layers we’ve settled, what still needs discussion, and what can wait until implementation.

**Displayed figure** · [Oil’s architecture and open design questions](architecture.html)

**Assistant** · `99.8` · 2027-01-01 19:01:03.675Z

> I'd estimate we're **roughly 70% through the architectural exploration** I originally envisioned. We've recorded 35 decisions, and we've covered most of the foundational runtime.
>
> That's architectural coverage. Implementation is still entirely ahead of us.
>
> ## What's left to explore
>
> I'd group the remaining work into six areas.
>
> | Area | Scope | Estimated depth |
> |---|---|---|
> | **Agent composition** | Traits, capabilities, lifecycle, required and optional dependencies | Medium |
> | **Context and compaction** | Context construction, token budgets, summarization, history management | Large |
> | **Memory** | Long-term memory, retrieval, learning, forgetting | Large |
> | **Scheduling and autonomy** | Recurring instructions, triggers, proactive behavior, notifications | Medium |
> | **Human interaction** | Approvals, suspended runs, concurrent requests within one thread | Medium |
> | **Automations** | Reusable Code Mode programs, deterministic execution, versioning | Medium |
>
> Context and memory are probably our two biggest remaining research topics.
>
> ## What I'd leave for implementation
>
> We've already established enough direction on these to avoid further architectural discussion for now.
>
> - Storage schemas and transactional boundaries
> - Exporter delivery and transactional outbox
> - OpenTelemetry instrumentation
> - Code Mode sandbox selection
> - MCP client and server implementation
> - Eval scoring and reporting
> - Cloudflare deployment
>
> ## Where I'd go next
>
> I'd continue bottom-up in this order.
>
> 1. **Agent composition**
> 2. Context and compaction
> 3. Memory
> 4. Human interaction
> 5. Scheduling and autonomy
> 6. Automations
>
> Then I'd do one final pass through the architecture using Fridgedoor as a design exercise, looking for anything we've missed before handing it off for implementation.
>
> The interesting thing about returning to [agent composition](../../../docs/explorations/composable-agents.md) now is that we originally approached it before deciding what an agent fundamentally was. We now have a much clearer understanding of what the underlying runtime provides and what a capability would actually need to contribute.

## Run 100

**User** · `100.1` · 2027-01-01 19:12:54.225Z

> Hmm I think context and compaction and memory can both be explored and solved more once we start implantation. Basically I want to know what questions we need to solve before we start coding

**Assistant update** · `100.2` · 2027-01-01 19:12:58.057Z

> I’ll narrow the backlog to decisions that could change the first Blood experiment and record context, compaction, and memory as implementation-time topics.

**Assistant** · `100.5` · 2027-01-01 19:13:25.076Z

> I think we're much closer to starting than my previous estimate suggested. We've made 35 architectural decisions, and most remaining questions would benefit from writing some Blood.
>
> There are really only **three questions I'd consider before coding.**
>
> ### 1. How do we compose an agent?
>
> We explored Cloudflare's capabilities approach before working bottom-up. I'd revisit it briefly now.
>
> - What does every Oil agent have by default?
> - What can an application opt into?
> - Is durable execution itself optional?
> - Can someone use the agent loop independently?
>
> This could influence how we structure the foundational code.
>
> ### 2. Who drives the loop?
>
> We've previously identified two approaches.
>
> - **Direct execution** — the loop calls injected Blood services.
> - **Action-based execution** — the loop returns actions for the host to execute.
>
> I'd lean toward direct execution with DI, but we could also resolve this through experimentation.
>
> ### 3. What do we build first?
>
> My recommendation is the smallest possible offline agent loop.
>
> - Faux model.
> - Injected Code Mode executor stub.
> - In-memory conversation.
> - A test demonstrating a model request, tool result and subsequent model response.
>
> Then incrementally introduce real dependencies and durability.
>
> ### Everything else can wait
>
> Context, compaction, memory, scheduling, automations, approvals, sandbox selection and storage implementation can all be explored as we encounter them.
>
> I've updated the [project handoff](../../../AGENTS.md) and [pre-implementation questions](../../../docs/questions.md#before-the-first-experiment) accordingly.
>
> **I'd have one more architectural conversation about agent composition, then start writing Blood.**

## Run 101

**User** · `101.1` · 2027-01-01 19:14:46.245Z

> Okay let’s talk about agent composition

**Assistant update** · `101.2` · 2027-01-01 19:14:48.750Z

> I’ll revisit the Cloudflare comparison and use Fridgedoor’s one-off and weekly dinner plans to work out what belongs in every agent.

**Assistant** · `101.6` · 2027-01-01 19:15:14.535Z

> I think we can approach this much more simply now that we've worked through durable execution.
>
> When we first explored [Cloudflare's capabilities](https://developers.cloudflare.com/agents/runtime/capabilities/), we identified six behaviors we wanted to support. Looking at them again, several are already accounted for by our existing decisions.
>
> | Behavior | Where I think it belongs |
> |---|---|
> | Persistent identity | Agent |
> | Persistent memory | Optional capability |
> | Durable execution | Core runtime |
> | Suspension | Run control |
> | Autonomy | Optional capability |
> | Concurrency | Actor model |
>
> I'd propose three categories for composing an Oil agent.
>
> ### 1. Core
>
> Every agent gets these behaviors.
>
> - Agent loop
> - Conversation and execution history
> - Events
> - Run control
> - Permissions
> - Code Mode as the exclusive tool interface
>
> ### 2. Dependencies
>
> These are replaceable through Blood's native DI.
>
> - Model provider
> - Primary store
> - Exporters
> - Code Mode executor
> - Tools
> - Authorization policies
> - Clock
>
> ### 3. Capabilities
>
> These extend what an agent can do.
>
> - Long-term memory
> - Scheduling
> - Automations
> - Notifications
> - MCP connection management
> - Potentially subagents and skills later
>
> I'd lean toward using Blood's native services and layers for composition before introducing a custom plugin system. We can discover whether we need additional abstractions as we implement capabilities.
>
> ## The interesting question — is durability optional?
>
> My inclination is that **every Oil agent should follow the same execution and recording model**, with durability determined by its dependencies.
>
> | | Simple chatbot | Fridgedoor |
> |---|---|---|
> | Agent loop | Yes | Yes |
> | Storage | In-memory | SQLite |
> | Model | OpenAI | OpenAI |
> | Recovery after process death | No | Yes, with a recovery-capable host |
> | Memory | No | Yes |
> | Scheduling | No | Yes |
> | Automations | No | Yes |
>
> This would also be particularly nice for evals. An in-memory agent would exercise the same execution logic as a durable agent.
>
> The alternative is to make durability itself a capability, allowing someone to instantiate a lightweight agent loop that knows nothing about recording execution history.
>
> I'm leaning toward **durability being intrinsic to Oil's architecture, with persistence being configurable.**
>
> What do you think?

## Run 102

**User** · `102.1` · 2027-01-01 20:24:31.995Z

> Yeah I agree, durability should be built in and you can just use an in memory store

**Assistant update** · `102.2` · 2027-01-01 20:24:34.950Z

> I’ll record that every Oil agent uses the same execution and recording path. I’ll also update the first proposed experiment to use an in-memory store and make clear what it can verify.

**Assistant** · `102.5` · 2027-01-01 20:25:11.780Z

> Locked in [D36 — Build durability into every agent loop](../../../docs/decisions/built-in-durability.md).
>
> Every agent follows the same execution and recording model. The injected store determines whether history survives a process restart.
>
> I think that leaves one composition question worth discussing before coding.
>
> **Do we need a formal capability system, or is Blood's native DI sufficient?**
>
> My inclination is to start with native DI. Let capabilities emerge as we implement features like scheduling and memory, then introduce a formal abstraction if we discover shared lifecycle requirements.

## Run 103

**User** · `103.1` · 2027-01-01 20:27:15.206Z

> Yes native to start

**Assistant update** · `103.2` · 2027-01-01 20:27:18.134Z

> I’ll record native Blood DI as Oil’s starting point and note what would justify adding a capability system later.

**Assistant** · `103.5` · 2027-01-01 20:27:51.260Z

> Locked in [D37 — Start with Blood’s native dependency injection](../../../docs/decisions/agent-composition.md).
>
> We'll revisit a formal capability system if shared lifecycle requirements emerge during implementation.
>
> That settles agent composition. I think we're ready to choose our first coding experiment. The remaining question of who drives the loop is something I'd explore through writing Blood.

## Run 104

**User** · `104.1` · 2027-01-01 20:29:33.918Z

> Can you translate all this into GitHub issues and milestones. The issues just need context, no coding examples. Order them in how you think we should start building. Add all the context needed for another agent to work on this project

**Assistant update** · `104.2` · 2027-01-01 20:29:37.016Z

> I’ll check Oil’s GitHub setup and the design notes, then turn the decisions into ordered milestones and issues. I’ll give each issue enough context for another agent to pick it up, including what to verify and which decisions are still open.

**Assistant update** · `104.6` · 2027-01-01 20:30:00.555Z

> The local Oil repo has no commits or remote, and I couldn’t find `jer-k/oil` on GitHub. I’ll create it as a private repo and include the design notes so issue links work for the next agent. I’ll separate the first offline loop from later experiments and deployment research.

**Assistant update** · `104.13` · 2027-01-01 20:30:55.845Z

> The private repo is live with the design notes and nine milestones. I’m writing the issues in build order, with links to the relevant decisions, prerequisites, and a concrete way to tell when each task is done.

**Assistant update** · `104.51` · 2027-01-01 20:33:18.922Z

> The first 14 issues are on GitHub, through the test for a retry surviving a laptop restart. T3 couldn’t attach them to this scratch thread because it has no tracker for Oil. I’ll include a linked roadmap in the repo so the next agent can navigate the full sequence.

**Assistant update** · `104.106` · 2027-01-01 20:34:52.462Z

> All 40 issues are filed. I’ll now check the published issues against the roadmap, including milestone assignments, dependency links, and coverage of all 37 decisions and 116 question IDs.

**Assistant** · `104.110` · 2027-01-01 20:35:15.490Z

> Created [jer-k/oil](https://github.com/jer-k/oil) as a private GitHub repository and pushed all our documentation.
>
> **40 issues across 9 milestones**, covering all 37 architectural decisions and 116 recorded questions.
>
> | Milestone | Issues |
> |---|---:|
> | [01 · First offline agent loop](https://github.com/jer-k/oil/milestone/1) | 4 |
> | [02 · Tools through Code Mode](https://github.com/jer-k/oil/milestone/2) | 4 |
> | [03 · Recovery on a laptop](https://github.com/jer-k/oil/milestone/3) | 6 |
> | [04 · Control a running agent](https://github.com/jer-k/oil/milestone/4) | 6 |
> | [05 · Repeatable evals and recordings](https://github.com/jer-k/oil/milestone/5) | 6 |
> | [06 · Live inference and tracing](https://github.com/jer-k/oil/milestone/6) | 4 |
> | [07 · Context and memory experiments](https://github.com/jer-k/oil/milestone/7) | 4 |
> | [08 · A long-lived Fridgedoor agent](https://github.com/jer-k/oil/milestone/8) | 3 |
> | [09 · Follow-up research and operations](https://github.com/jer-k/oil/milestone/9) | 3 |
>
> Every issue includes context, prerequisites, acceptance criteria, relevant decisions and research links. No coding examples.
>
> I also updated the [agent handoff](https://github.com/jer-k/oil/blob/main/AGENTS.md) and created an [ordered implementation roadmap](https://github.com/jer-k/oil/blob/main/docs/roadmap.md).
>
> All issues and milestone assignments were verified. T3 couldn't attach the issues to this scratch thread, but everything is available on GitHub.
>
> **Start with [#1 — Set up a reproducible local Blood workspace](https://github.com/jer-k/oil/issues/1).** Another agent should be able to pick it up without needing this conversation.

## Run 105

**User** · `105.1` · 2027-01-01 20:38:58.520Z

> Make it public

**Assistant update** · `105.2` · 2027-01-01 20:39:01.621Z

> I’ll check Oil’s published files and issues for credentials or private data, then make the repository public and verify it’s accessible without signing in.

**Assistant** · `105.6` · 2027-01-01 20:39:33.979Z

> [jer-k/oil](https://github.com/jer-k/oil) is now public. Verified anonymous access to the repository and roadmap.

## Run 106

**User** · `106.1` · 2027-01-01 23:24:24.372Z

> I'm questioning these first few tickets and wondering if I need to look through all of them. They don't read like tickets describing implementation steps. They're weirdly written scenarios

**Assistant update** · `106.2` · 2027-01-01 23:24:30.301Z

> I’ll review all 40 tickets against the build order and check whether each one tells an implementation agent what to build, what’s out of scope, and how to verify it.

**Run interrupt request** · 2027-01-01T23:24:37.442Z · completed

**Run interrupt result** · 2027-01-01T23:24:37.474Z · interrupted

## Run 107

**User** · `107.1` · 2027-01-01 23:25:08.478Z

> No read, the first 4. Then compare to something like higher level like "build the inner agent loop, look at these docs and decisions"

**Assistant update** · `107.2` · 2027-01-01 23:25:12.704Z

> I’ll read only issues #1–#4 and compare them with a single “Build the inner agent loop” ticket that points to the relevant decisions.

**Assistant** · `107.4` · 2027-01-01 23:25:21.208Z

> Reading those four, I see the problem. I translated our architectural discussions into a sequence of experiments, and in doing so buried the actual implementation work.
>
> I'd keep #1 as a workspace setup ticket and consolidate #2–4 into something like this.
>
> ---
>
> ## Build the inner agent loop
>
> Implement the core agent loop in `oil.agent`. This is the foundational primitive upon which the rest of Oil will be built.
>
> The loop should accept conversation input, invoke a model, handle Code Mode requests, incorporate execution results into the conversation and continue until the model produces a final response.
>
> ### Scope
>
> - Define the core conversation, run, turn and step types.
> - Define the model provider interface and implement the faux model.
> - Define the primary storage interface and implement an in-memory store.
> - Define the Code Mode executor interface with a test implementation.
> - Implement the agent loop using Blood's native dependency injection.
> - Record execution intent and outcomes throughout the loop.
> - Add tests covering direct responses and multi-turn tool execution.
>
> ### Out of scope
>
> Live model providers, persistent storage, real sandbox execution and crash recovery.
>
> ### Relevant decisions
>
> - [D06 — Agent loop](https://github.com/jer-k/oil/blob/main/docs/decisions/agent-loop.md)
> - [D19 — Faux model](https://github.com/jer-k/oil/blob/main/docs/decisions/faux-model.md)
> - [D22 — Execution vocabulary](https://github.com/jer-k/oil/blob/main/docs/decisions/execution-vocabulary.md)
> - [D26 — Durable facts](https://github.com/jer-k/oil/blob/main/docs/decisions/durable-facts.md)
> - [D31 — Code Mode](https://github.com/jer-k/oil/blob/main/docs/decisions/code-mode.md)
> - [D36 — Built-in durability](https://github.com/jer-k/oil/blob/main/docs/decisions/built-in-durability.md)
> - [D37 — Agent composition](https://github.com/jer-k/oil/blob/main/docs/decisions/agent-composition.md)
>
> ---
>
> That's the level of abstraction I'd use throughout the backlog. The soccer lookup and grocery examples already live in our documentation and can inform the implementation agent's tests.
>
> I suspect we could consolidate the 40 issues into considerably fewer implementation-oriented tickets.
>
> I haven't changed anything on GitHub yet. Is this closer to what you envisioned?

## Run 108

**User** · `108.1` · 2027-01-01 23:27:04.275Z

> Yes, I expected you to break apart the tickets based on our hierarchy. Maybe the whole inner loop is too big for a single ticket and it can be broken down into separate pieces. But I think we need to restart on ticket writing

**Assistant update** · `108.2` · 2027-01-01 23:27:07.343Z

> I’ll rebuild the backlog around Oil’s architecture. I’ll split the inner loop into pieces that can be implemented and tested independently, then update GitHub and the handoff. I’ll check for existing work before replacing any tickets.

**Assistant update** · `108.9` · 2027-01-01 23:27:59.314Z

> Issue #1 is complete, and #2 already has an open pull request. I’ll preserve that work and use #3 for the model provider and faux model, then #4 for the inner loop. I’ll keep scenario details in the linked docs and fold tickets that only describe tests into the components they verify.

**Assistant update** · `108.52` · 2027-01-01 23:30:28.982Z

> I’ve drafted the core tickets around specific deliverables, including the in-memory store, provider interface, inner loop, and tool dispatcher. Five tickets cover tests or behavior that fit inside another component. I’ll keep their issue numbers as pointers to the replacement work so existing links still make sense.

**Assistant update** · `108.68` · 2027-01-01 23:33:37.727Z

> GitHub now has 34 open tickets across nine milestones. I verified the issue assignments directly, including the five consolidated tickets, and confirmed #2 still shows as in progress. I’ll publish the updated roadmap and check that it matches GitHub.

**Assistant** · `108.70` · 2027-01-01 23:33:49.001Z

> Rewrote the [GitHub backlog](https://github.com/jer-k/oil/issues) around our architecture. **34 open tickets across nine milestones.**
>
> The first milestone now reads:
>
> 1. [Set up a reproducible local Blood workspace](https://github.com/jer-k/oil/issues/1) — completed
> 2. [Implement the in-memory primary store](https://github.com/jer-k/oil/issues/2) — in progress
> 3. [Define the model provider interface and implement the faux model](https://github.com/jer-k/oil/issues/3)
> 4. [Build the inner agent loop](https://github.com/jer-k/oil/issues/4)
>
> Each implementation ticket now describes the component, responsibilities, scope exclusions, verification criteria and relevant architectural decisions.
>
> I consolidated five scenario-only tickets into their owning components and preserved existing issue numbers and ongoing work.
>
> The [updated roadmap](https://github.com/jer-k/oil/blob/main/docs/roadmap.md) contains the recommended build order. I'd use [#4](https://github.com/jer-k/oil/issues/4) as the representative example of the new writing style.

## Run 109

**User** · `109.1` · 2027-01-01 23:37:41.532Z

> Did you update #2? I closed the PR since it wasn't meaningful. Where should I have the other agent start?

**Assistant update** · `109.2` · 2027-01-01 23:37:48.545Z

> I’ll check the current wording of #2, what landed on `main`, and what the closed PR covered before recommending where the other agent should start.

**Assistant** · `109.6` · 2027-01-01 23:38:09.024Z

> Yes, I rewrote [#2](https://github.com/jer-k/oil/issues/2), but I preserved its original scope because the PR was already underway. Looking at it again, it's still too narrow. Implementing storage for a single model attempt in isolation doesn't give us a particularly useful component.
>
> **I'd have the other agent start with [#3 — Model provider interface and faux model](https://github.com/jer-k/oil/issues/3).**
>
> I'd give it these instructions:
>
> > Start from main and implement #3. Ignore the dependency on #2 for now. Focus on designing the provider-independent model interface and implementing the faux model using Blood's native DI. Read the relevant architectural decisions. We'll introduce storage when we build the inner agent loop in #4.
>
> That gives us a meaningful first component, followed by the agent loop, where we'll have a concrete reason to design storage.
>
> I'd also fold #2 into #4 and update the dependencies accordingly.

## Run 110

**User** · `110.1` · 2027-01-01 23:40:54.797Z

> Okay, so I'll close #2 and you can update #4?

**Assistant update** · `110.2` · 2027-01-01 23:40:59.413Z

> I’ll fold the in-memory store into #4, remove #3’s dependency on #2, and update the roadmap and handoff to match. I’ll leave closing #2 to you.

**Assistant update** · `110.8` · 2027-01-01 23:41:58.036Z

> Both tickets are updated on GitHub. #3 now stands alone after workspace setup, and #4 owns recording and storage. I’ll check the repository for stale references to #2 and publish the matching handoff.

### Compaction 7

**2027-01-01T23:42:08.470Z** · `110.10` · Codex line 5585 · Adjacent input counts 183,336 → 28,665.

[Read the findings](README.md#what-changed-at-each-boundary) · [Inspect the record](compactions.json)

**Assistant** · `110.11` · 2027-01-01 23:42:10.609Z

> Done. You can close #2.
>
> The implementation order is now:
>
> 1. [#3 — Model provider interface and faux model](https://github.com/jer-k/oil/issues/3) — Start here. No storage dependency.
> 2. [#4 — Build the inner agent loop](https://github.com/jer-k/oil/issues/4) — Includes the primary store interface, in-memory implementation and execution history.
>
> I updated both tickets, the milestone, roadmap and agent instructions, and pushed everything to `main`.
>
> The other agent can start #3 immediately.

## Run 111

**User** · `111.1` · 2027-01-01 23:45:43.092Z

> And everything else is updated as well? Show me how the tickets map to our hierarchy

**Assistant update** · `111.2` · 2027-01-01 23:45:47.353Z

> I’ll compare the live GitHub issues and milestones with the architecture and roadmap, then show where each ticket fits and flag any gaps.

**Assistant update** · `111.9` · 2027-01-01 23:46:32.167Z

> All 33 open issues match the roadmap on title, milestone, and prerequisites. I found one wrinkle in GitHub’s progress reporting. #2 is marked completed even though its implementation moved into #4. I’ll show that distinction in the map.

**Displayed figure** · [Oil architecture and GitHub build order](ticket-map.html)

**Assistant** · `111.14` · 2027-01-01 23:47:29.545Z

> Yes. I audited all 40 GitHub issues against our [architecture](https://github.com/jer-k/oil/blob/main/docs/architecture.md) and [implementation roadmap](https://github.com/jer-k/oil/blob/main/docs/roadmap.md).
>
> - **33 open issues** across nine milestones.
> - **30 implementation tickets** and three deferred design tickets.
> - All open issue titles, milestone assignments and documented dependencies match the roadmap.
> - No open ticket depends on #2.
> - Every agreed architectural component has implementation coverage.
>
> One bookkeeping caveat is that GitHub counts #2 as completed, although its work remains in #4.
>
> **I'm comfortable having the other agent start with [#3](https://github.com/jer-k/oil/issues/3).** I would review #4 together once we have the model interface implemented, since that's where several of our architectural decisions first come together.

## Run 112

**User** · `112.1` · 2027-01-02 03:06:51.344Z

> Okay thanks, working better now. I’m curious, are you able to introspect this conversation? Are the messages stored locally? Can you see the compactions?

**Assistant update** · `112.2` · 2027-01-02 03:06:56.663Z

> I’ll check what T3 exposes for this thread and what’s stored locally, including whether compactions leave a visible record.

**Assistant** · `112.11` · 2027-01-02 03:07:36.536Z

> Yes! I just inspected this conversation (`local-thread:oil`) directly. This is particularly interesting given what we're building with Oil.
>
> ## What's stored locally
>
> There are two independent layers.
>
> | Layer | Storage | Contents |
> |---|---|---|
> | T3 Code | SQLite database (`~/.t3/userdata/statev2.sqlite`) | Messages, runs, tool activity, compaction events |
> | Codex | JSONL session log (`~/.codex/sessions/2026/12/30/rollout-2026-12-30T10-26-37-[local-id].jsonl`) | Execution history, model interactions, token usage, replacement histories |
>
> I verified that our very first message is still stored locally.
>
> ## Our compaction history
>
> **We've already gone through seven compactions** in this conversation.
>
> | Compaction | What we were discussing |
> |---|---|
> | 1 | Cloudflare Agents and traits |
> | 2 | Permissions and context |
> | 3 | Eval dependency injection |
> | 4 | Durable execution and Temporal |
> | 5 | Tool effects and recovery |
> | 6 | Local hosting and Cloudflare |
> | 7 | Restructuring issues #2 and #4 |
>
> Both T3 and Codex independently record all seven.
>
> ## What I can inspect
>
> - Original conversation messages, including those preceding compaction.
> - When compaction occurred.
> - Which messages were retained in the replacement history.
> - Tool activity and token usage.
> - The structure of each compaction record.
>
> The actual compacted summary payload is encrypted in the Codex session log, so I can't directly read those historical summaries from disk.
>
> ## Why this is interesting for Oil
>
> We've essentially been using a working example of our proposed architecture throughout this conversation.
>
> The original execution history survives compaction. The model's working context can change independently. The host maintains its own representation of the conversation and execution lifecycle.
>
> That's remarkably close to what we discussed for Oil's durable event history, context assembly and recoverable compaction.
>
> **We could use this very conversation as a case study when we get to [#33 — Recoverable conversation compaction](https://github.com/jer-k/oil/issues/33).** We now have seven real examples to investigate.

## Run 113

**User** · `113.1` · 2027-01-02 03:24:46.154Z

> Okay excellent, I was hoping to hear that. Could you create a branch and a document and commit everything about this conversation? It would be really great to have the full history, the compaction points, and all of that. I think it would really help us in building out our feature
