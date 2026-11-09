---
title: "Spring AI 2.1.0-RC2 Available Now"
source: "Spring Blog"
category: "人工智能"
score: 70
published: "2026-11-09T08:00:00+08:00"
link: "https://spring.io/blog/2026/11/09/spring-ai-2-1-0-RC2-available-now"
tags: ["Spring AI", "DecisionModel", "MCP协议"]
---

# Spring AI 2.1.0-RC2 Available Now

Spring AI 2.1.0-RC2发布，新增DecisionModel类型化决策API、工具调用增量流与新MCP协议支持。

[阅读原文](https://spring.io/blog/2026/11/09/spring-ai-2-1-0-RC2-available-now)

## 内容

On behalf of the Spring AI team and everyone who has contributed, I'm happy to announce that Spring AI 2.1.0-RC2 has been released and is now available from Maven Central!

[Release notes](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.0-RC2) | [Upgrade notes](https://docs.spring.io/spring-ai/reference/2.1/upgrade-notes.html#upgrading-to-2-1-0) | [Reference documentation](https://docs.spring.io/spring-ai/reference/2.1/index.html)

2.1.0-RC2 builds on [2.1.0-RC1](https://spring.io/blog/2026/10/23/spring-ai-2-1-0-RC1-available-now) and delivers `DecisionModel`, a new API for typed yes/no, choice and score decisions, together with the first things that are built on it. It also adds tool call delta streaming, extends the pre-computed embeddings support to five more vector stores, brings server support for the new MCP protocol revision, and upgrades to the Anthropic Java SDK 3.x.

## New in this release

**Decision Models**

Many decisions in an application have a small, known set of possible results: yes or no, one of a few categories, or a level on a scale. You could ask a chat model, but it answers with free text, and you must turn that text into a reliable result yourself. The new `DecisionModel` API is made for these decisions. You describe the possible results, and the model picks one and tells you how likely each result is, instead of generating text.

It follows the shape of the other model APIs: a `DecisionPrompt` goes in, a `DecisionResponse` comes out, and `DecisionOptions` tune the call. A prompt holds an input (a text, a set of named fields, or a conversation) and one or more named questions:

* `YesNoQuestion`, answered with the probability of yes.
* `ChoiceQuestion`, answered with the selected option and, when the provider reports them, the probability of each option.
* `ScoreQuestion`, answered with a level of an ordered scale, such as `unhappy`, `neutral`, `happy`.

```
DecisionResponse response = decisionModel.call(DecisionPrompt.builder()
    .text("My new headphones arrived yesterday, but the left side doesn't work. Can I get my money back?")
    .question("defect", YesNoQuestion.builder()
        .text("Does the customer report a defect?")
        .whenYes("Part of the item does not work as it should")
        .whenNo("The item works, and the message is about something else")
        .build())
    .question("topic", ChoiceQuestion.builder()
        .text("What is the message about?")
        .option("delivery", "Where an order is, or when it will arrive")
        .option("product", "A problem with an item the customer received")
        .option("account", "Login, address or payment details")
        .option("other", "None of the above")
        .build())
    .question("satisfaction", ScoreQuestion.of("How satisfied is the customer?", "unhappy", "neutral", "happy"))
    .build());

// open a repair ticket automatically only when the model is very sure
boolean defect = response.getYesNo("defect").isYes(0.9);
String topic = response.getChoice("topic").getValue();
int satisfaction = response.getScore("satisfaction").getNearestLevel();
```

Because the answer carries probabilities, your application decides how sure the model must be before it acts. A decision model is still a machine learning model and not a rule engine, so its answers are not deterministic, and the reference documentation explains how to think about thresholds and wrong answers. Classification, guardrails such as stopping a prompt injection before it reaches a chat model, and everyday business logic are the typical uses.

Three implementations are available:

* **OpenAI**: [OpenAiDecisionModel](https://docs.spring.io/spring-ai/reference/2.1/api/decision/openai-decision.html), backed by the OpenAI Decisions API and auto-configured by the OpenAI starter under `spring.ai.openai.decision`.
* **Ollama**: [OllamaDecisionModel](https://docs.spring.io/spring-ai/reference/2.1/api/decision/ollama-decision.html), auto-configured by the Ollama starter. It uses `d1-omni:600m` by default and can pull the model at startup with `spring.ai.ollama.init.pull-model-strategy=when_missing`. It is the quickest way to try the API, since it runs on your machine and needs no API key.
* **System One**: [SystemOneDecisionModel](https://docs.spring.io/spring-ai/reference/2.1/api/decision/systemone-decision.html), built on the TypeSafe Java SDK. One model serves every server that speaks the System One protocol, such as TypeSafe Jev, Laya and Ollama. It is not auto-configured: you create it from a `TypeSafeClient`.

Decision model calls are observed with the `decision` operation name, and the new `spring-ai-autoconfigure-model-decision-observation` module adds token usage metrics.

Other Spring AI features are already built on the new API:

* **RAG post-processors.** `DecisionDocumentReranker` reorders the retrieved documents by asking whether each one answers the query, and `DecisionDocumentFilter` screens them for prompt injection, contradictions and relevance before they reach the prompt. Both fan the per-document calls out over an executor, and can run them on virtual threads. They fail open, keeping a document the model could not judge and logging the count, and the filter can fail closed instead.
* **Tool search.** `DecisionToolIndex` is a fourth `ToolIndex` strategy next to the regex, Lucene and vector indexes. It asks a decision model which indexed tool best serves the request and, in the same call, whether any tool applies at all, so it can report that no tool fits instead of handing back the nearest wrong one. Enable it in the tool search advisor with `spring.ai.chat.client.tool-search-advisor.tool-index-type=decision`, and tune it with the `decision.applicability-threshold` and `decision.minimum-relevance` properties under the same prefix.

**Tool call argument streaming**

Models stream the arguments of a tool call piece by piece, and until now Spring AI only exposed the complete call. The tool call argument deltas of Anthropic, OpenAI (Chat Completions and Responses), Amazon Bedrock Converse and DeepSeek are now streamed as `ToolCallPart`s marked as partial, so a UI can show a tool call while the model is still writing it. The complete call still follows, at the same index.

A partial `ToolCallPart` is not a tool call: `getToolCalls()` and `hasToolCalls()` skip it, `ToolCallingManager` and `ToolCallingAdvisor` ignore it, and the request converters do not send it back to the provider. `MessageAggregator` skips partial parts as well, so advisors outside the tool calling loop, such as chat memory, see the deltas but never persist a tool call without its result, and a stream that stops in the middle of a tool call no longer aggregates to a call with truncated arguments.

**Your own embeddings in more vector stores**

M1 added `VectorStore.upsert()` to write vectors you computed yourself, and RC1 added `similaritySearch(float[], SearchRequest)` to search with your own query vector, for pgvector, Qdrant, Redis, Elasticsearch and OpenSearch. Both are now also implemented by:

* Neo4j
* MongoDB Atlas
* Typesense
* MariaDB
* Chroma

See [Searching with a User-Supplied Query Embedding](https://docs.spring.io/spring-ai/reference/2.1/api/vectordbs.html#searching-with-precomputed-embeddings) in the reference documentation.

**MCP 2026-07-28 ("modern") server**

The Spring AI MCP server can now speak the [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) revision of the Model Context Protocol, next to the existing STDIO, SSE, STREAMABLE and STATELESS servers. Activate it with `spring.ai.mcp.server.protocol=MODERN`.

The revision drops `initialize` and sessions. `server/discover` is a cacheable request, every request carries the protocol version and the client capabilities, server-initiated input such as elicitation, sampling and roots becomes a multi round-trip request, and change notifications go over `subscriptions/listen`. The integration builds on the modern API of the MCP Java SDK 2.2 (currently 2.2.0-M2) and brings:

* WebMVC and WebFlux transports that serve the revision over a single POST endpoint, with server-sent event streaming, and STDIO support.
* In-memory repositories for tools, prompts, resources and completions, with runtime `add` and `remove`, change broadcasts and paging.
* Modern method callbacks for `@McpTool`, `@McpResource`, `@McpPrompt` and `@McpComplete`. A method can declare `McpModernSyncRequestContext` to read the request data and the multi round-trip fields, and `McpSyncNotifier` to report progress.
* `requiredCapabilities` on the three annotations, which lists the client capabilities a method cannot work without. The server answers with an error before the method runs.
* New definition attributes: `@McpIcon`, `@McpArg(title)`, `@McpResource(size, ttlMs, cacheScope)` and `@McpToolParam(header = true)`.
* New properties under `spring.ai.mcp.server.modern.*`.

```
@McpTool(name = "delete_task", description = "Deletes a task after asking the user to confirm",
        requiredCapabilities = McpClientCapability.ELICITATION_FORM)
public CallToolOutcome deleteTask(McpSyncNotifier notifier, McpModernSyncRequestContext ctx,
        @McpToolParam(description = "Task id") String id) {
    // null on the first call, before the client has answered
    Map<?, ?> answer = ctx.inputResponse("confirm", Map.class);
    if (answer == null) {
        notifier.progress(10, 100.0, "asking for confirmation");
        Map<String, Object> schema = Map.of("type", "object",
                "properties", Map.of("confirmed", Map.of("type", "boolean")));
        return InputRequiredResult.builder()
            .elicit("confirm", ElicitFormRequest.builder("Delete task " + id + "?", schema).build())
            .requestState(id)
            .build();
    }
    ...
}
```

Annotated tools, resources and prompts of a STATELESS server migrate with the property change alone. For a STREAMABLE server, the session-bound `ctx.elicit` and `ctx.sample` calls become multi round-trip requests as above, and `ctx.progress` becomes `McpSyncNotifier`. Client logging, `ctx.roots()` and `ctx.ping()` have no equivalent in the modern context yet. Working samples for both migrations are in [spring-ai-examples](https://github.com/spring-projects/spring-ai-examples/pull/151). Only the synchronous API type is supported for now, and `type=ASYNC` with `protocol=MODERN` fails at startup. See the [modern server](https://docs.spring.io/spring-ai/reference/2.1/api/mcp/mcp-modern-server-boot-starter-docs.html) reference page.

**Smaller additions**

* `SessionService` exposes the version-checked append through `appendEvents(sessionId, events, expectedVersion)` and `getEventVersion(sessionId)`. Code that derives events from the log can now write them safely under concurrency, and the system message check applies to every event of the batch.
* Anthropic Java SDK upgraded from 2.72.0 to 3.4.0 (see the upgrade notes below).

## Upgrade notes

A few changes may need a code change on your side. Details of the Anthropic and tool call streaming changes are in the [upgrade notes](https://docs.spring.io/spring-ai/reference/2.1/upgrade-notes.html#upgrading-to-2-1-0):

* The Anthropic Java SDK 3.x defaults to the API version `2026-10-21`, which rejects `temperature`, `topP` and `topK`, even when you set them to their default values. Spring AI keeps the sampling methods and Boot properties, but deprecates them. Values set as model defaults or as request overrides are discarded and never sent, and a `WARN` message lists them, so remove them from your configuration. Extended thinking no longer requires `temperature(1.0)`. The Anthropic [migration guide](https://docs.spring.io/spring-ai/reference/2.1/api/chat/anthropic-migration.html) covers the details.
* Anthropic API keys are now sent as `Authorization: Bearer` instead of `X-Api-Key`.
* `spring.ai.vectorstore.typesense.embedding-dimension` no longer defaults to `1536`. It is passed to the store only when set, so that the vector size comes from the schema of an existing collection or, for a new one, from the embedding model.
* `TypesenseVectorStore` fails initialization when reading the collection fails for any reason other than "not found". Before, startup continued.
* The prompt tokens of Anthropic and Bedrock Converse now include the tokens read from and written to the prompt cache (see the fixes below), so they and the `gen_ai.usage.input_tokens` observation attribute report higher values for requests that use prompt caching. For Anthropic, `Usage.getTotalTokens()` includes the cached tokens too. If your application adds the cache tokens to the prompt tokens by hand to compensate, remove that adjustment, or they are counted twice.
* A custom `ChatModel` that streams a tool call only as partial parts must now also emit the complete `ToolCallPart`, at the same index.
* `DeepSeekChatModel` streams through the new `DeepSeekApi.chatCompletionStreamRaw`. A `DeepSeekApi` subclass that overrides `chatCompletionStream` is no longer called by it, and a test mock that only stubs `chatCompletionStream` makes streaming fail with a `NullPointerException`. Override or stub `chatCompletionStreamRaw` instead.

## Fixes

* Anthropic and Bedrock Converse: the prompt tokens, and the `gen_ai.usage.input_tokens` observation attribute derived from them, underreported the input of cached requests, because the provider's input tokens exclude the cache read and cache write tokens. They are now the sum of all three, in the call and the streaming paths. For Anthropic streaming, the cache usage of `message_start` is retained when later deltas omit it.
* MCP: a tool that collides with another one keeps its resolved name. After a `tools/list_changed` refresh, two connections exposing the same tool could get the same name, and the callback providers failed with "Multiple tools with the same name".
* Typesense: a search with `topK` above 10 returned at most 10 documents, and an auto-configured store never read the vector size from the collection schema. The new `upsert` also fails when Typesense returns fewer import results than documents sent, for example for a document that cannot be serialized to JSON, instead of reporting success.

## Dependencies and build

* Spring Boot 4.2.0-RC2
* MCP Java SDK 2.2.0-M2
* Anthropic Java SDK 3.4.0
* TypeSafe Java SDK 0.4.0

## Contributors

Thank you to everyone who worked on this release:

[@Ajax-1](https://github.com/Ajax-1), [@iuliiasobolevska](https://github.com/iuliiasobolevska), [@sobychacko](https://github.com/sobychacko), [@ThomasVitale](https://github.com/ThomasVitale), [@tzolov](https://github.com/tzolov) and [@dimitarproynov](https://github.com/dimitarproynov)

## What's next

2.1.0 GA is next. Between now and then, we will focus on feedback on the features above.

## Get started

Try the release candidate in an existing application, or start a new one on [start.spring.io](https://start.spring.io). DecisionModel and the new MCP "modern" server are new APIs, and we would like to hear how they fit your use cases before GA — [open an issue](https://github.com/spring-projects/spring-ai/issues) if something is broken, or [start a discussion](https://github.com/spring-projects/spring-ai/discussions) to tell us what you would like to see next.

## Resources

[Project Page](https://spring.io/projects/spring-ai/) | [GitHub](https://github.com/spring-projects/spring-ai) | [Issues](https://github.com/spring-projects/spring-ai/issues) | [Reference documentation](https://docs.spring.io/spring-ai/reference/2.1/index.html)
