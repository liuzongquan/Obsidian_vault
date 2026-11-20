---
title: "Spring AI 2.1.0 GA and 2.0.3 GA Available Now"
source: "Spring Blog"
category: "人工智能"
score: 78
published: "2026-11-20T08:00:00+08:00"
link: "https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now"
tags: ["Spring AI 2.1", "MCP", "Agent harness"]
---

# Spring AI 2.1.0 GA and 2.0.3 GA Available Now

Spring AI 2.1.0 GA 发布，新增无状态 MCP 支持、决策模型 API、Session 记忆与审批式工具调用。

[阅读原文](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now)

## 内容

On behalf of the Spring AI team and everyone who has contributed, I'm happy to announce that Spring AI 2.1.0 has been released and is now available from Maven Central!

[Release notes](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.0) | [Upgrade notes](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/spring-ai-2-1.html) | [Reference documentation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/index.html)

Spring AI 2.1 arrives five months after [2.0.0 GA](https://spring.io/blog/2026/06/12/spring-ai-2-0-0-GA-available-now). It is built on Spring Boot 4.2 and contains more than 430 commits from 86 contributors. This post covers everything that changed since 2.0.0: the features of the 2.1 milestones and release candidates, what was added after RC2, and the additions that already shipped in 2.0.1 and 2.0.2.

The short version:

* **MCP 2026-07-28.** Servers and clients for the new, stateless revision of the Model Context Protocol, next to the existing ones.
* **Decision Models.** A new model API for typed yes/no, choice and score decisions, with three providers.
* **A richer message model.** Messages hold ordered parts, so reasoning, tool calls and provider-specific blocks survive a round trip. The OpenAI Responses API is supported next to Chat Completions.
* **The building blocks of an agent harness.** The Session API, with session memory, compaction and recall, replaces `ChatMemory`. Tool calls can wait for a person's approval and are limited per turn, and guardrail refusals are marked as such.
* **Your own embeddings.** Eleven vector stores can write and search with vectors you computed yourself.
* **New reference documentation**, organized around tasks, with a quickstart and tutorials.
* **Security.** Fixes for 13 CVEs, which Spring AI 2.0.3 has as well.
* **Next: Spring AI Agent.** A new project for composing and orchestrating agents, built on Spring AI 2.1, starts **incubating** in early December. See [What's next](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now#whats-next).

The following map shows the building blocks of Spring AI 2.1, with the community projects in blue. It comes from the new reference documentation, where the blocks link to their pages.

[![The building blocks of Spring AI 2.1: the ChatClient with advisors, tool calling, memory and the agent harness, the model APIs and providers, vector stores and RAG, MCP, observability, the Session API, and the Spring AI community projects](https://raw.githubusercontent.com/spring-io/spring-io-static/refs/heads/main/blog/tzolov/20261119/spring-ai-project-map.svg)](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/index.html)

## MCP 2026-07-28

The [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) revision is a redesign of the Model Context Protocol. It is stateless: there is no `initialize` handshake and no session, every request carries the protocol version and the client capabilities, and server-initiated input such as elicitation and sampling becomes a multi round-trip request. Spring AI 2.1 supports this "modern" protocol on both sides, on top of the MCP Java SDK 2.2.0 and next to the existing STDIO, SSE, Streamable HTTP and stateless servers and clients.

**Servers**

Set `spring.ai.mcp.server.protocol=MODERN`. The same `@McpTool`, `@McpResource`, `@McpPrompt` and `@McpComplete` beans and `ToolCallback`s you use with the other protocols are served unchanged, over WebMVC, WebFlux or STDIO. Both API types are supported. With `spring.ai.mcp.server.type=ASYNC`, methods return a `Mono` and report progress through `McpAsyncNotifier`:

```
@McpTool(name = "index", description = "Indexes the given paths")
public Mono<String> index(McpAsyncNotifier notifier, @McpToolParam(description = "paths") List<String> paths) {
    return Flux.range(0, paths.size())
        .concatMap(i -> notifier.progress(i + 1, (double) paths.size(), paths.get(i)).then(index(paths.get(i))))
        .then(Mono.just("Indexed " + paths.size() + " paths"));
}
```

A method can answer with an `InputRequiredResult` to ask the user for input, and declare the client capabilities it cannot work without with `requiredCapabilities`. Tools, resources and prompts can be added and removed at runtime, and clients hear about it over `subscriptions/listen`. See [MCP 2026-07-28 Servers](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/mcp/server/modern.html), which also has migration notes for the existing servers.

**Clients**

A Streamable HTTP connection speaks the modern protocol when its `protocol` property says so. Legacy and modern connections work side by side, and one tool callback provider returns the tools of both:

```
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            billing:
              url: http://localhost:8081
            tickets:
              url: http://localhost:8080
              protocol: MODERN
```

A modern client holds no session and is cheap to create, so a client can stand for a single caller. The `client-scope` of a connection is `PER_REQUEST` by default, so every `ChatClient` request gets its own client. `SHARED` keeps one client for an application that calls the server under a single identity, and `CUSTOM` lets a bean of yours select the client, for example one for each user. With `listen=true` the connection hears about tool changes as they happen, and the tools of a server that cannot be reached are left out for a cool-down period instead of failing the request. `spring.ai.mcp.client.type=ASYNC` is supported as well. See [MCP 2026-07-28 Connections](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/mcp/client/modern.html).

**Also new for MCP**

* One generic `McpServerCustomizer` customizes the server and transport builders of every server type.
* Streamable HTTP servers can cap their session state with `maxSessions` and `sessionIdleTimeout`.
* MCP annotations work in GraalVM native images, and annotated server methods are registered regardless of the order in which beans are created.

## Decision Models

Many decisions in an application have a small, known set of results: yes or no, one of a few categories, or a level on a scale. A chat model answers with free text, which you must turn into a reliable result yourself. The new [`DecisionModel`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/models/decision.html) API is made for these decisions. You describe the possible results, and the model picks one and tells you how likely each result is.

```
DecisionResponse response = decisionModel.call(DecisionPrompt.builder()
    .text("My new headphones arrived yesterday, but the left side doesn't work. Can I get my money back?")
    .question("defect", YesNoQuestion.builder()
        .text("Does the customer report a defect?")
        .whenYes("Part of the item does not work as it should")
        .whenNo("The item works, and the message is about something else")
        .build())
    .question("satisfaction", ScoreQuestion.of("How satisfied is the customer?", "unhappy", "neutral", "happy"))
    .build());

// open a repair ticket automatically only when the model is very sure
boolean defect = response.getYesNo("defect").isYes(0.9);
int satisfaction = response.getScore("satisfaction").getNearestLevel();
```

The following diagram, from the reference documentation, shows the same example with a third question, about the topic of the message: the prompt, the single call of the model, the answers with their probabilities, and what the code reads from each answer. The probabilities, and what the code does with the results, are examples.

[![The support triage example: a DecisionPrompt with a customer message and three questions, one call of the DecisionModel, a DecisionResponse with the probabilities of each answer, and what the code reads from them](https://raw.githubusercontent.com/spring-io/spring-io-static/refs/heads/main/blog/tzolov/20261119/decision-triage-example.svg)](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/models/decision.html)

Because the answer carries probabilities, your application decides how sure the model must be before it acts. Classification, guardrails such as stopping a prompt injection before it reaches a chat model, and everyday business logic are the typical uses. Three implementations are available, each auto-configured by a Boot starter:

* **[OpenAI](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/openai/decision.html)**: `OpenAiDecisionModel`, backed by the OpenAI Decisions API and configured under `spring.ai.openai.decision`.
* **[Ollama](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/ollama/decision.html)**: `OllamaDecisionModel`, with `d1-omni:600m` as the default model. It runs on your machine and needs no API key, which makes it the quickest way to try the API.
* **[System One](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/systemone.html)**: `SystemOneDecisionModel`, for every server that speaks the System One protocol, such as TypeSafe, Laya, llmman and Ollama. The client of the protocol is part of Spring AI, in `spring-ai-systemone`, and the new `spring-ai-starter-model-systemone` starter configures it under `spring.ai.systemone`.

Other Spring AI features are built on the API:

* **RAG.** [`DecisionDocumentReranker`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/rag/modules.html) reorders the retrieved documents by asking whether each one answers the query. `DecisionDocumentFilter` screens them for prompt injection, contradictions and relevance before they reach the prompt.
* **Tool search.** [`DecisionToolIndex`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/tool-search.html#decision-tool-index) asks a decision model which indexed tool best serves the request and whether any tool applies at all, so it can report that no tool fits instead of returning the nearest wrong one.

**Building on Decision Models**

The community-maintained [Spring AI Decision Extensions](https://spring-ai-community.github.io/spring-ai-decision-extensions/latest/) project provides ready-made building blocks on top of the API. It depends only on `DecisionModel`, so it works with each of the three implementations:

* [`DecisionJudge`](https://spring-ai-community.github.io/spring-ai-decision-extensions/latest/judge/DecisionJudge/): a model-as-a-judge made of narrow criteria, each with its own threshold, all answered in one call.
* [`DecisionSelfRefineAdvisor`](https://spring-ai-community.github.io/spring-ai-decision-extensions/latest/self-refine/DecisionSelfRefineAdvisor/): an advisor that judges every chat response and, when it falls short, calls the model again with the defect as feedback.
* [`DecisionGuardrailAdvisor`](https://spring-ai-community.github.io/spring-ai-decision-extensions/latest/guardrails/DecisionGuardrailAdvisor/): advisors that screen the user message and the reply against a set of hazards, with one decision call for each text. Their refusals are marked as a `GuardrailRefusal`, described under "Guardrail refusals" below.
* Patterns for acting on answers: whether to act, confirm or escalate, how much the answers vary between calls, and several scores weighed into one.

[Building on Decision Models](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/models/decision.html#decision-extensions) in the reference documentation shows a `ChatClient` that combines them.

## A richer message model

**Message Parts**

Until 2.0, a Spring AI message was a text plus side lists of tool calls and media. That shape cannot represent what current models return: reasoning interleaved with tool calls, text between images, or provider-specific blocks that must be sent back unchanged on the next turn.

`AssistantMessage`, `UserMessage` and `ToolResponseMessage` now hold their content as an ordered list of [`MessagePart`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/models/chat.html#message-parts) entries: `TextPart`, `ReasoningPart`, `ToolCallPart`, `ToolResultPart`, `MediaPart` and `UnknownPart`. Parts keep the order the provider produced them in. A `ReasoningPart` or `ToolCallPart` can carry an `OpaquePayload`, such as an Anthropic thinking signature or a Gemini thought signature, that is replayed unchanged. `UnknownPart` keeps the raw JSON of a block an adapter does not model yet, so nothing is silently dropped.

```
UserMessage question = UserMessage.builder()
    .part(TextPart.of("What changed between these two charts?"))
    .part(MediaPart.of(firstChart))
    .part(MediaPart.of(secondChart))
    .build();

AssistantMessage answer = chatModel.call(new Prompt(question)).getResult().getOutput();
for (ReasoningPart reasoning : answer.getReasoning()) {
    System.out.println("Reasoning: " + reasoning.text());
}
System.out.println(answer.getText());
```

All chat models of the core project produce and consume parts natively: OpenAI (Chat Completions and Responses), Anthropic, Google GenAI, Amazon Bedrock Converse, Ollama, Mistral AI and DeepSeek. The familiar accessors (`getText()`, `getMedia()`, `getToolCalls()` and the new `getReasoning()`) are views over the parts, so existing code keeps working. [Message Parts: Reasoning That Survives the Round Trip](https://spring.io/blog/2026/10/28/spring-ai-message-parts-reasoning-replay) explains the design and what each model gains.

**OpenAI Responses API**

The new `OpenAiResponsesChatModel` talks to OpenAI's `/v1/responses` endpoint, next to the Chat Completions-based `OpenAiChatModel`. Starting with GPT-5.4, Chat Completions does not support tool calling combined with a reasoning effort other than `none`, while Responses does. If you build an agent on a current OpenAI flagship model, this is the endpoint to use. Switching is a single property:

```
# chat-completions (default) | responses
spring.ai.openai.chat.api=responses
```

Each item of a Responses reply becomes one part, in order, and the encrypted reasoning content is handed back unchanged across tool calls. The model is stateless: every call sends the whole `Prompt`, so memory, advisors and RAG work as they do with `OpenAiChatModel`. `HostedTool` enables the tools OpenAI runs on its side: web search, file search, code interpreter, remote MCP and image generation. See the [OpenAI Responses](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/openai/responses.html) reference page.

**Tool call argument streaming**

Models stream the arguments of a tool call piece by piece. Anthropic, OpenAI (both APIs), Bedrock Converse and DeepSeek now stream these deltas as `ToolCallPart`s marked as partial, so a UI can show a tool call while the model is still writing it. The complete call still follows, at the same index. A partial part is not a tool call: `getToolCalls()` and the tool calling loop skip it, and it is never stored in memory.

**Finish reason categories**

Providers name the reason a model stopped differently: `stop`, `end_turn`, `STOP`, `content_filter`, `SAFETY` and so on. Next to the raw finish reason, every `Generation` now reports a [`FinishReasonCategory`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/chatclient/responses.html#finish-reason-categories) that is the same for every provider: `COMPLETED`, `TRUNCATED`, `TOOL_CALL`, `FILTERED`, `OTHER` or `UNSPECIFIED`.

```
ChatGenerationMetadata metadata = chatResponse.getResult().getMetadata();
if (metadata.getFinishReasonCategory() == FinishReasonCategory.FILTERED) {
    // a safety filter stopped the answer, or the model refused to answer
}
```

## Building blocks for agents

A model on its own only predicts text. What turns it into an agent is the harness around it: the loop, the tools, the memory, the permissions and the checks. The new [Agents](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/agents/index.html#agent-harness) page of the reference documentation maps each of these responsibilities to Spring AI. Several of them are new in 2.1.

**Session API**

`ChatMemory` stores a flat list of messages per conversation id. Long conversations and agents need more than that, so Spring AI now includes the [Session API](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/index.html), ported from the community Spring AI Session project. A session keeps a conversation as an append-only log of events. Session memory, its first use, builds the prompt from a view of that log:

* **Structured events.** Every message is a `SessionEvent`, stored with all its message parts. Event types of your own can record what else happened in the same log.
* **Turn-aware compaction.** Triggers decide when the history has grown too large, and a strategy decides what leaves the view, optionally with a summary of what is dropped. A [compaction](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/compaction.html) always cuts on a turn boundary, so the model never sees a tool call without its result. It never rewrites the log: it appends a boundary that defines the view from then on.
* **Recall.** What a compaction takes out of the view stays in the log. [`SessionService.searchEvents`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/recall.html) finds it again with a keyword search, and `SessionRecallTools` gives the model the same search as the `conversation_search` tool.
* **A repository SPI.** [`JdbcSessionRepository`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/stores/session-jdbc.html) supports PostgreSQL, MySQL, MariaDB, Microsoft SQL Server and H2, with idempotent, version-checked appends. A store of your own can be verified against the contract tests in `spring-ai-test`.

Add the `spring-ai-starter-model-session-jdbc` starter, register the session advisors, and pass a session id with every call:

```
@Bean
ChatClient chatClient(ChatModel chatModel, SessionService sessionService) {
    return ChatClient.builder(chatModel)
        .defaultAdvisors(SessionAdvisors.builder(sessionService)
            .compaction(new TurnCountTrigger(20), WindowCompactionStrategy.builder().lastTurns(10).build())
            .build())
        .defaultTools(SessionRecallTools.builder(sessionService).build())
        .build();
}

String answer = chatClient.prompt()
    .user("What did we decide about the invoice?")
    .advisors(SessionAdvisors.session(sessionId))
    .toolContext(Map.of(SessionRecallTools.SESSION_ID_CONTEXT_KEY, sessionId))
    .call()
    .content();
```

The advisors keep no state of their own, so any application instance can run any turn of a session. There is deliberately no default session, since a shared one would silently merge the histories of different users. The [Extension Points](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/extending.html) page describes how a library records events of its own and places advisors around the session advisors.

> `ChatMemory`, its advisors and its repositories are **deprecated, for removal in 3.0.0**. Each deprecation names its replacement, and [Chat Memory to Session Memory](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/session-memory.html) maps one API onto the other. `VectorStoreChatMemoryAdvisor` stays, since sessions have no semantic recall counterpart yet.

**Tool call confirmation**

Booking a flight, deleting a file or sending an email are actions a person may want to approve first. A tool can now ask for that:

```
@Tool(description = "Book a flight", requiresConfirmation = true)
String bookFlight(String flightNumber) {
    return bookingService.book(flightNumber);
}
```

When the model calls such a tool, the tool calling loop pauses before any call of the reply runs, and the reply goes back to your application with the calls that wait for a decision. Your application collects a `ToolCallDecision` per call, runs them with `ToolCallingManager.executeToolCalls(prompt, reply, decisions)`, and sends the results as its next request. The loop keeps no state while it waits: the prompt and the paused reply hold everything needed to continue, so a pause survives a restart if your application stores them. A `ToolCallConfirmationPolicy` decides which calls need confirmation: by the tool's metadata, by name for tools you do not own, such as MCP tools, or by inspecting the arguments. Session memory answers the tool calls that a pause left without a result when the user moves on instead of deciding. See [Tool Call Confirmation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/confirmation.html).

**Tool call limits**

A loop that never ends is an expensive failure. The tool calling loop now limits the calls per tool and the total calls of a turn, 40 and 150 by default, configurable under `spring.ai.tools.limits.*`. When a limit is reached, the loop either ends with a `ToolCallLimitExceededException` or tells the model that the limit was reached and lets it continue. Token usage is accumulated across all rounds of the loop.

**Guardrail refusals**

When a [guardrail](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/resilience/guardrails.html) blocks a request, it returns a refusal in place of the model's answer. Such a reply is now marked as a `GuardrailRefusal`, and the rest of the advisor chain treats it accordingly: `StructuredOutputValidationAdvisor` does not ask the model again, `SemanticCacheAdvisor` does not cache it, and `ChatClient.entity(...)` throws a `GuardrailRefusalException`. That exception extends the new `ContentFilteredException`, which `entity(...)` throws for a response that a provider's safety filter stopped and that cannot be converted. One `catch` covers both:

```
try {
    Order order = chatClient.prompt().user(message).call().entity(Order.class);
}
catch (ContentFilteredException ex) {
    reply("Sorry, I can't help with that.");
}
```

## Vector stores and RAG

**Your own embeddings**

`VectorStore.add()` always computes embeddings with the store's own embedding model. Sometimes you already have the vectors: a batch API computed them overnight, another team owns the embedding pipeline, or a multimodal model embedded an image. [`VectorStore.upsert()`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/rag/vector-store/index.html#writing-precomputed-embeddings) stores a vector as given, and [`similaritySearch(float[], SearchRequest)`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/rag/vector-store/index.html#searching-with-precomputed-embeddings) searches with a query vector you computed yourself:

```
vectorStore.upsert(List.of(new EmbeddedDocument(document, embedding)));

List<Document> results = vectorStore.similaritySearch(queryEmbedding,
        SearchRequest.builder().topK(5).similarityThreshold(0.7).build());
```

Writing the same id again replaces the row, so an ingestion job with stable ids can be re-run safely. Every vector is checked against the width of the index before anything is written, and the store's embedding model does not embed anything. Both operations are implemented by pgvector, Qdrant, Redis, Elasticsearch, OpenSearch, Neo4j, MongoDB Atlas, Typesense, MariaDB, Chroma and Couchbase. [Using Your Own Embeddings in Spring AI 2.1](https://spring.io/blog/2026/10/28/spring-ai-upsert-own-embeddings) walks through an example.

**Smaller additions**

* `TokenTextSplitter` supports [chunk overlap](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/rag/etl/transformers.html#_chunk_overlap). It is opt-in, and chunks are the same as before without it.
* `PagePdfDocumentReader` accepts page ranges, and the Tika document reader moves to Tika 4.0.0.
* `PgVectorStore` can use an existing table with different column names.
* `MongoDBAtlasVectorStore` can write upserts in bulk with `bulkUpsertBatchSize`.
* `MilvusVectorStore` can be scoped to partitions.
* The Redis vector store auto-configuration accepts custom metadata fields contributed as a bean.

## Models and modalities

* **OpenAI.** Speech and transcription support streaming, and the speech model has an `instructions` option. `OpenAiChatModel` populates rate-limit metadata and propagates per-call headers. An `OpenAiConnectionDetails` bean lets Testcontainers or Docker Compose supply the connection to an OpenAI-compatible server in development and tests.
* **Anthropic.** Moves to the Anthropic Java SDK 3.x. Thinking blocks are preserved when tool calls are replayed, and prompt caching covers citation documents.
* **Google GenAI.** New [image generation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/google-genai/image.html), [text-to-speech](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/google-genai/speech.html) and [transcription](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/google-genai/transcription.html) models, and `ToolChoice` support for the chat model.
* **Amazon Bedrock Converse.** A one-hour cache TTL, cached tool results, reasoning content that is preserved on tool replay, and region resolution that follows the default rules of the AWS SDK.
* **DeepSeek.** `thinking` and `reasoningEffort` options.
* **Mistral AI.** Moderation moves to Mistral Moderation 2.
* **Qxotic jinfer.** Thanks to the Qxotic AI team, the community-maintained [jinfer](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/jinfer/index.html) integration provides chat, embedding, text-to-speech and transcription models that run inside the JVM.

The [Chat Model Comparison](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/models/comparison.html) page shows what each provider supports.

## Observability

* Text-to-speech models (OpenAI, ElevenLabs, Google GenAI), transcription models (OpenAI, Google GenAI) and Stability AI image generation are observed with Micrometer, like chat and embedding models.
* Image models now also produce the `gen_ai.client.token.usage` metric.
* Decision model calls are observed, with token usage metrics.
* The prompt tokens of Anthropic and Bedrock Converse include the tokens read from and written to the prompt cache.
* Anthropic streaming requests stay in the caller's trace, and tool call observations get the correct parent span.

The [Observability](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/observability/index.html) page describes every observation, and the new [Metrics Reference](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/observability/metrics.html) lists the metrics and their tags.

## New reference documentation

The [reference documentation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/index.html) was reorganized around tasks and concepts, and checked against the 2.1 source:

* A [Quickstart](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/get-started/quickstart.html) and four tutorials: [Chat with Your Documents](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tutorials/rag.html), [Give the Model Tools](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tutorials/tools.html), [A Conversational App with Sessions](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tutorials/sessions.html) and [Build and Use an MCP Server](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tutorials/mcp.html).
* Core features such as ChatClient, tool calling, memory, RAG, MCP, agents, evaluation, observability and resilience each have their own section. Model APIs, integrations and upgrade guides are separate from them.
* Community-maintained projects are labelled as such, and the [Community-Maintained Integrations](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/community/index.html) page describes their support and security terms.
* Every page of the old structure redirects to its new location.

## Security and reliability

### CVEs fixed in this release

Spring AI 2.1.0 fixes the following CVEs. Spring AI 2.0.3 is available as well and fixes them on the 2.0.x line.

* [CVE-2026-59336 - Incomplete SSRF blocklist in spring-ai-bedrock-converse URLValidator](https://spring.io/security/cve-2026-59336)
* [CVE-2026-59337 - Full prompt logged at WARN](https://spring.io/security/cve-2026-59337)
* [CVE-2026-59338 - Unbounded Tika text extraction can exhaust JVM memory](https://spring.io/security/cve-2026-59338)
* [CVE-2026-59339 - Denial of Service via uncontrolled recursion in FilterExpressionTextParser](https://spring.io/security/cve-2026-59339)
* [CVE-2026-59340 - Denial of Service via crafted PDF in PagePdfDocumentReader](https://spring.io/security/cve-2026-59340)
* [CVE-2026-59344 - User-controlled filter keys can bypass Coherence metadata filtering](https://spring.io/security/cve-2026-59344)
* [CVE-2026-59345 - Denial of Service via regex-recursion](https://spring.io/security/cve-2026-59345)
* [CVE-2026-59348 - Incomplete Escaping in RedisChatMemoryRepository Query Methods](https://spring.io/security/cve-2026-59348)
* [CVE-2026-59361 - RediSearch Query Injection and Tenant Isolation Bypass in RedisFilterExpressionConverter](https://spring.io/security/cve-2026-59361)
* [CVE-2026-59369 - Typesense Vector Store filter expression injection bypasses tenant isolation](https://spring.io/security/cve-2026-59369)
* [CVE-2026-59415 - TypesenseVectorStore doDelete filter injection via document ID allows unintended document deletion](https://spring.io/security/cve-2026-59415)
* [CVE-2026-59417 - Cross-User Information Disclosure and Cache Poisoning in Spring AI Redis Semantic Cache](https://spring.io/security/cve-2026-59417)
* [CVE-2026-59442 - Broken Logical Grouping Expression in TypesenseFilterExpressionConverter](https://spring.io/security/cve-2026-59442)

The milestones and release candidates of 2.1.0 do not have these fixes, so upgrade from them to 2.1.0. Some of the fixes change behavior, see "Upgrading from 2.0" below.

Spring AI 2.0.1 fixed seven more CVEs, listed in [its announcement](https://spring.io/blog/2026/08/21/spring-ai-2-0-1-available-now), and all of these fixes are part of 2.1.0 as well. The MCP server transports no longer put exception messages into error responses.

### Reliability fixes

The feedback from teams who moved to 2.0 led to many fixes, most of them in streaming and tool calling:

* OpenAI streaming merges tool call deltas by index, reports token usage, and honors the configured timeout again. A cancelled stream no longer leaks the HTTP response.
* `ToolCallingAdvisor` keeps the changes that `doBeforeCall` and `doBeforeStream` make, and `StructuredOutputValidationAdvisor` no longer repeats tool call requests.
* OpenAI strict mode works for tool schemas that do not come from Spring AI, such as MCP tool schemas.
* Advisors accept null context values.
* Document readers close their resource streams, and malformed PDFs are handled.
* Filters were fixed for Milvus, Cassandra, Qdrant and `SimpleVectorStore`.

## Upgrading from 2.0

Spring AI 2.1 is built on Spring Boot 4.2, so upgrade both together. For most applications, updating the two versions is all it takes. [Upgrading to 2.1](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/spring-ai-2-1.html) lists the changes that may need attention, and dedicated guides cover the move to the [Anthropic Java SDK 3.x](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/anthropic-sdk.html) and from [Chat Memory to Session Memory](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/session-memory.html).

If you upgrade from 2.0.2 or earlier, also read the notes for [2.0.2 and 2.0.3](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/spring-ai-2-0.html#upgrading-to-2-0-3), because three of the security fixes above change behavior:

* `SemanticCacheAdvisor` requires a [`SemanticCacheScopeResolver`](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/spring-ai-2-0.html#_mandatory_scope_resolver_for_semanticcacheadvisor), and cached responses are shared only between requests of the same scope. The auto-configuration registers the advisor only when the application defines a resolver bean.
* `TikaDocumentReader` extracts at most [10,000,000 characters](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/spring-ai-2-0.html#_tikadocumentreader_text_extraction_limit) of a document by default, and fails for a document with more text.
* The Typesense vector store writes [filter values](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/spring-ai-2-0.html#_typesense_vector_store_filter_value_escaping_hardened) as backtick literals and rejects values that contain a backtick.

## From the Spring AI Community

Community projects extend Spring AI beyond the core project. They are maintained by their own authors and released on their own schedule. See [Support and Security](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/community/index.html#community-support) for what that means.

* **[Spring AI Session](https://github.com/spring-ai-community/spring-ai-session)** is being archived. Its core, its JDBC store and its advisors are now the Session API of Spring AI 2.1. The new **[Spring AI Session Extensions](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/)** community project is where further session repositories and session features are built. Its first release, [0.11.0](https://github.com/spring-ai-community/spring-ai-session-extensions/releases/tag/v0.11.0), adds a turn status for each session, tool call confirmations that are kept in the session log and resumed on any instance, and a Kafka session repository. The project is experimental.
* **[Spring AI TypeSafe](https://github.com/spring-ai-community/spring-ai-typesafe)** is being archived in favor of the `DecisionModel` API of Spring AI 2.1 and the new **[Spring AI Decision Extensions](https://spring-ai-community.github.io/spring-ai-decision-extensions/latest/)** community project, first released as [0.5.0](https://github.com/spring-ai-community/spring-ai-decision-extensions/releases/tag/v0.5.0). The client, the RAG post-processors and the tool index moved into Spring AI. The judge, the self-refine and guardrail advisors and the patterns moved to [Decision Extensions](https://github.com/spring-ai-community/spring-ai-decision-extensions), described in the Decision Models section above.
* **[Spring AI Agent Utils](https://github.com/spring-ai-community/spring-ai-agent-utils)** released 0.11.0 to 0.14.0 since 2.0: Auto-Dream memory consolidation, a pluggable `ExecBackend` with a Docker backend for sandboxed execution, `InterruptAdvisor` and `ToolCallListener` to control the agent loop, and classpath skills in GraalVM native images. [0.14.0](https://github.com/spring-ai-community/spring-ai-agent-utils/releases/tag/v0.14.0) moves to Spring AI 2.1 and its session module.
* **[Spring AI A2A](https://github.com/spring-ai-community/spring-ai-a2a)** [0.4.0](https://github.com/spring-ai-community/spring-ai-a2a/releases/tag/v0.4.0) moves to the A2A Java SDK 1.4.0.Final.
* **[Spring AI ACP Harness Client](https://spring-ai-community.github.io/spring-ai-acp-harness-client/)** is a new project that gives a Spring application one programming model for coding agents that speak the Agent Client Protocol, such as Goose, Codex and OpenCode.
* **[MCP Security](https://github.com/spring-ai-community/mcp-security)** [0.1.14](https://github.com/spring-ai-community/mcp-security/releases/tag/v0.1.14) hardens MCP servers with Origin header validation and issuer URL validation.
* **[Spring AI AgentCore](https://github.com/spring-ai-community/spring-ai-agentcore)** connects Spring AI to Amazon Bedrock AgentCore: runtime endpoints, identity, memory, browser and code interpreter.

## What's next

* **Spring AI Agent.** The harness features of 2.1 serve one agent built with `ChatClient`. The next step is what surrounds agents in production: composing several agents, each with its own model, tools and permissions, defining flows in code as typed graphs, and runs that resume after a crash or wait for a person. We plan to publish it in early December as a separate project under [Spring Projects Experimental](https://github.com/spring-projects-experimental), built on Spring AI 2.1, and to merge it into Spring AI 3.0 next year. A `ChatClient` can run as an agent, with its advisors and its tool loop, and an agent can be a tool of a `ChatClient`, so existing applications can adopt it step by step.
* **Session stores and features.** Session repositories for the stores that only have a `ChatMemory` repository today, such as Cassandra, Neo4j, MongoDB and Redis, are planned before `ChatMemory` is removed in 3.0.0. They are built in the [Spring AI Session Extensions](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/) community project, which starts with a Kafka repository, together with further session features such as the turn status.
* **MCP.** Today, properties configure a 2026-07-28 client connection for Streamable HTTP on the JDK `HttpClient`. Spring AI 2.1.1, planned for December, adds the missing STDIO and WebClient client transports. We are also exploring dual-era support on both sides: a server that answers legacy and 2026-07-28 clients alike, and a client connection that works with a server of either protocol. Beyond that, we will follow the revision as it evolves, in the MCP Java SDK and in the Spring AI abstractions and annotations built on it.

## Further reading

* [Spring AI 2.1 Message Parts: Reasoning That Survives the Round Trip](https://spring.io/blog/2026/10/28/spring-ai-message-parts-reasoning-replay)
* [Using Your Own Embeddings in Spring AI 2.1](https://spring.io/blog/2026/10/28/spring-ai-upsert-own-embeddings)
* [Spring AI Modular RAG and TypeSafe Jev: Retrieve More, Keep Only What Answers](https://spring.io/blog/2026/10/02/spring-ai-modular-rag-typesafe-jev). It was written for TypeSafe Jev. The same post-processors are now `DecisionDocumentReranker` and `DecisionDocumentFilter`.
* The announcements of [2.1.0-M1](https://spring.io/blog/2026/09/25/spring-ai-2-1-0-M1-available-now), [2.1.0-RC1](https://spring.io/blog/2026/10/23/spring-ai-2-1-0-RC1-available-now) and [2.1.0-RC2](https://spring.io/blog/2026/11/09/spring-ai-2-1-0-RC2-available-now), which describe each feature in more detail

## Contributors

Spring AI 2.1 has been made possible by the Spring AI team and a community that keeps growing. Thank you to everyone who contributed since 2.0.0:

[@56wj](https://github.com/56wj), [@Ajax-1](https://github.com/Ajax-1), [@ashakirin](https://github.com/ashakirin), [@Ashfaqbs](https://github.com/Ashfaqbs), [@Ayush0612005](https://github.com/Ayush0612005), [@chabinhwang](https://github.com/chabinhwang), [@chaechaepower](https://github.com/chaechaepower), [@chemicL](https://github.com/chemicL), [@chengwudi1](https://github.com/chengwudi1), [@chensishang](https://github.com/chensishang), [@chuuminggg](https://github.com/chuuminggg), [@CodeTrainerMan](https://github.com/CodeTrainerMan), [@CryoThrust](https://github.com/CryoThrust), [@Dennisadira](https://github.com/Dennisadira), [@dimitarproynov](https://github.com/dimitarproynov), [@dlwldn30](https://github.com/dlwldn30), [@DragonFSKY](https://github.com/DragonFSKY), [@draviteja](https://github.com/draviteja), [@durgadasepalli](https://github.com/durgadasepalli), [@ericbottard](https://github.com/ericbottard), [@EvanYao826](https://github.com/EvanYao826), [@fatan](https://github.com/fatan), [@flex-ilsub](https://github.com/flex-ilsub), [@gaoxiaolei-s59](https://github.com/gaoxiaolei-s59), [@gh7035](https://github.com/gh7035), [@guanxuc](https://github.com/guanxuc), [@herder](https://github.com/herder), [@hutiefang76](https://github.com/hutiefang76), [@ikaitist](https://github.com/ikaitist), [@ilayaperumalg](https://github.com/ilayaperumalg), [@imgusguo](https://github.com/imgusguo), [@iuliiasobolevska](https://github.com/iuliiasobolevska), [@JamesBLewis](https://github.com/JamesBLewis), [@jewoodev](https://github.com/jewoodev), [@jhpark1227](https://github.com/jhpark1227), [@kamalcis](https://github.com/kamalcis), [@Kehrlann](https://github.com/Kehrlann), [@kezhenxu94](https://github.com/kezhenxu94), [@kimnamu](https://github.com/kimnamu), [@lazer-dev](https://github.com/lazer-dev), [@leeworms](https://github.com/leeworms), [@lejuho](https://github.com/lejuho), [@liushenling2001](https://github.com/liushenling2001), [@Lubaoshuai](https://github.com/Lubaoshuai), [@martin-grofcik](https://github.com/martin-grofcik), [@mdnayanmia31](https://github.com/mdnayanmia31), [@MKP999](https://github.com/MKP999), [@nicolaskrier](https://github.com/nicolaskrier), [@OneZero-Y](https://github.com/OneZero-Y), [@OreOreDa](https://github.com/OreOreDa), [@pengjonas](https://github.com/pengjonas), [@pengmoubuaixuexi](https://github.com/pengmoubuaixuexi), [@prachipanditrao](https://github.com/prachipanditrao), [@pyg410](https://github.com/pyg410), [@quaff](https://github.com/quaff), [@QuarkOS](https://github.com/QuarkOS), [@Rainmemery](https://github.com/Rainmemery), [@ralla0405](https://github.com/ralla0405), [@rea9r](https://github.com/rea9r), [@rvullriede](https://github.com/rvullriede), [@ryujungkyun](https://github.com/ryujungkyun), [@sbrannen](https://github.com/sbrannen), [@sdeleuze](https://github.com/sdeleuze), [@sdudzin](https://github.com/sdudzin), [@sedhossein](https://github.com/sedhossein), [@seeun0210](https://github.com/seeun0210), [@seo92js](https://github.com/seo92js), [@Seol-JY](https://github.com/Seol-JY), [@sharanrenukeshbharmshetty](https://github.com/sharanrenukeshbharmshetty), [@sobychacko](https://github.com/sobychacko), [@ss-bhatt](https://github.com/ss-bhatt), [@stack3mpty](https://github.com/stack3mpty), [@strogiyotec](https://github.com/strogiyotec), [@subhashpolisetti](https://github.com/subhashpolisetti), [@thjanssen](https://github.com/thjanssen), [@ThomasVitale](https://github.com/ThomasVitale), [@TimurRakhmatullin86](https://github.com/TimurRakhmatullin86), [@tzolov](https://github.com/tzolov), [@ultramancode](https://github.com/ultramancode), [@vinayreddykalluri](https://github.com/vinayreddykalluri), [@wantaekchoi](https://github.com/wantaekchoi), [@xujiantop-crypto](https://github.com/xujiantop-crypto), [@YashRL](https://github.com/YashRL), [@yyyCode](https://github.com/yyyCode), [@ZhangDT-sky](https://github.com/ZhangDT-sky) and [@zxuhan](https://github.com/zxuhan)

## Get started

Try 2.1 on [start.spring.io](https://start.spring.io) or upgrade an existing application, starting with the [Quickstart](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/get-started/quickstart.html) or the [upgrade notes](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/upgrading/spring-ai-2-1.html). [Open an issue](https://github.com/spring-projects/spring-ai/issues) if something is broken, or [start a discussion](https://github.com/spring-projects/spring-ai/discussions) to tell us what you would like to see next.

Cheers!

## Resources

[Project Page](https://spring.io/projects/spring-ai/) | [GitHub](https://github.com/spring-projects/spring-ai) | [Issues](https://github.com/spring-projects/spring-ai/issues) | [Reference documentation](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/index.html)
