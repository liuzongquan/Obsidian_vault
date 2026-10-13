---
title: "One Agent Development Kit, five languages"
source: "Google Cloud Blog"
category: "综合"
score: 80
published: "2026-10-13T20:22:00+08:00"
link: "https://cloud.google.com/blog/topics/developers-practitioners/one-agent-development-kit-five-languages/"
tags: ["ADK", "多语言支持", "A2A"]
---

# One Agent Development Kit, five languages

谷歌Agent Development Kit统一支持Python、Go、TypeScript、Java、Kotlin，共用MCP与A2A协议。

[阅读原文](https://cloud.google.com/blog/topics/developers-practitioners/one-agent-development-kit-five-languages/)

## 内容

When we talk about agents, that doesn't necessarily mean we're talking about Python. In today's modern ecosystem, an agent might run as a high-concurrency Go microservice on [Cloud Run](https://cloud.google.com/run), or [live inside a browser tab](https://github.com/google/adk-js/blob/main/core/src/models/chrome_prompt_llm.ts) calling Chrome's on-device model. Yet many agent frameworks assume a Python-only stack. That assumption forces teams to either spin up a Python service just for their agent workloads, or to build agent orchestration logic from scratch in their own language.

Google's [Agent Development Kit (ADK)](https://adk.dev/) removes that trade-off with coverage for [Python](https://github.com/google/adk-python), [Go](https://github.com/google/adk-go), [TypeScript](https://github.com/google/adk-js), [Java](https://github.com/google/adk-java), and [Kotlin](https://github.com/google/adk-kotlin). Each version of the ADK is built from the ground up for its own runtime and type system, while sharing a unified architecture with interoperability through open protocols.

## A shared foundation

Picking a language doesn't lock in your architecture: all five support the same open protocols. ADK includes a [Model Context Protocol](https://modelcontextprotocol.io/) client in every language, so a custom tool exposed as an MCP server can be called from any of them immediately.

For multi-agent systems, ADK supports the [Agent2Agent (A2A)](https://github.com/a2aproject/A2A) protocol, allowing an agent to communicate with a remote agent over HTTP. Through A2A, agents written in different languages or frameworks are interoperable.

## Starting agent-first

To get started, run the one-time setup command to check your Google Cloud authentication, install the CLI, and then set up first-party ADK skills in coding agents like [Antigravity](https://antigravity.google/), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), or [Codex](https://github.com/openai/codex):

code\_block
:   <ListValue: [StructValue([('code', 'uvx google-agents-cli setup'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f54001310d0>)])]>

Then, run the scaffold command to generate a working project with A2A endpoints and deployment config for Cloud Run, [Gemini Enterprise Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime), or [Google Kubernetes Engine (GKE)](https://cloud.google.com/kubernetes-engine):

code\_block
:   <ListValue: [StructValue([('code', '# Scaffold an ADK project (use --agent adk for Python or --agent adk\_go for Go)\r\nagents-cli scaffold create my-go-agent \\\r\n --agent adk\_go \\\r\n --deployment-target cloud\_run \\\r\n --region us-central1'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f54001306d0>)])]>

Both the [ADK for Python](https://github.com/google/adk-python/tree/main/.agents/skills/adk-agent-builder) and [ADK for Kotlin](https://github.com/google/adk-kotlin/tree/main/.agents/skills/adk-kotlin-agent-builder) repositories also ship agent builder skills in their source trees, and the [`adk.dev/llms.txt`](https://adk.dev/llms.txt) resource gives any coding agent on-demand API documentation across all five languages.

![one-agent-development-kit-five-languages-architecture](https://storage.googleapis.com/gweb-cloudblog-publish/images/one-agent-development-kit-five-languages-a.max-1000x1000.jpg)

Coding-agent skills scaffold your project while MCP and A2A connect all five language runtimes.

## Hands-on view of each ADK

The clearest way to feel the difference between the five languages is to define the same weather tool in each one and see how its design fits the runtime.

### Python

In [ADK for Python](https://github.com/google/adk-python/blob/main/contributing/samples/core/quickstart/agent.py), you don't need a decorator or a schema builder class. You pass a plain Python function into the `tools` parameter, and ADK inspects its signature, type hints, and docstring at startup to automatically construct the tool declaration and [Pydantic](https://docs.pydantic.dev/latest/) parameter schema:

code\_block
:   <ListValue: [StructValue([('code', 'from google.adk.agents.llm\_agent import Agent\r\n\r\n\r\ndef get\_weather(city: str) -> dict:\r\n """Retrieves the current weather report for a specified city.\r\n\r\n Args:\r\n city (str): The name of the city for which to retrieve the weather report.\r\n """\r\n return {"status": "success", "report": f"Sunny and 72F in {city}."}\r\n\r\n\r\nroot\_agent = Agent(\r\n name="weather\_agent",\r\n model="gemini-3.8-flash",\r\n instruction="Answer questions about the weather in a city.",\r\n tools=[get\_weather],\r\n)'), ('language', 'lang-py'), ('caption', <wagtail.rich\_text.RichText object at 0x7f5400130e50>)])]>

Beyond fast prototyping, Python is ADK's reference implementation, shipping the broadest set of Google Cloud integrations ([BigQuery](https://cloud.google.com/bigquery), [Spanner](https://cloud.google.com/spanner), [Bigtable](https://cloud.google.com/bigtable)) and model adapters ([Gemini](https://ai.google.dev/gemini-api/docs), Anthropic, OpenAI, LiteLLM). Paired with the `adk eval` or `agents-cli eval run` commands, its evaluation tooling scores agent trajectories against golden datasets in continuous integration (CI) to test the whole system end to end, even when your production service runs in another language.

### Go

While Python leads in experimentation and evaluation, [ADK for Go](https://github.com/google/adk-go/blob/main/examples/quickstart/main.go) hits the sweet spot for production backend engineering.

A Go tool function takes the [`agent.Context`](https://pkg.go.dev/google.golang.org/adk/v2/agent#Context) configuration and a strongly typed input struct. The [`functiontool.New`](https://pkg.go.dev/google.golang.org/adk/v2/tool/functiontool#New) function uses Go generics to infer both the input and output schemas from your `struct` tags:

code\_block
:   <ListValue: [StructValue([('code', 'type GetWeatherArgs struct {\r\n\tCity string `json:"city" jsonschema:"The city to look up weather for."`\r\n}\r\n\r\ntype GetWeatherResult struct {\r\n\tReport string `json:"report"`\r\n}\r\n\r\nfunc getWeather(\_ agent.Context, args GetWeatherArgs) (GetWeatherResult, error) {\r\n\treturn GetWeatherResult{Report: "Sunny and 72F in " + args.City}, nil\r\n}\r\n\r\nweatherTool, err := functiontool.New(functiontool.Config{\r\n\tName: "get\_weather",\r\n\tDescription: "Retrieves the current weather report for a city.",\r\n}, getWeather)'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5400133290>)])]>

Because the `functiontool.New` function is generic over your handler's signature, the Go compiler verifies that your function matches the expected contract before your binary ever runs.

Go was also the first language after Python to ship the [ADK 2.0 Graph Workflow runtime](https://pkg.go.dev/google.golang.org/adk/v2/workflow). When you need deterministic control flow alongside LLM reasoning, the `workflow.New` function wires agents and plain Go functions into a directed graph with conditional routing and parallel steps:

code\_block
:   <ListValue: [StructValue([('code', 'ag, err := workflowagent.New("order\_pipeline", []workflow.Edge{\r\n\t{From: workflow.Start, To: triageNode},\r\n\t{From: triageNode, To: fulfillNode, Route: workflow.StringRoute("fulfill")},\r\n\t{From: fulfillNode, To: notifyNode},\r\n})'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5400133b90>)])]>

Where Go really stands out is in production on Cloud Run and GKE. A compiled Go agent packages onto a roughly 2 MiB [Google distroless static base image](https://github.com/GoogleContainerTools/distroless), with no language VM or heavy dependency tree. A static Go binary binds to its port as soon as the container starts, skipping the module imports of [dynamic languages](https://docs.cloud.google.com/run/docs/tips/general) and the JAR unpacking and JIT warmup of [JVM services](https://docs.cloud.google.com/run/docs/tips/java).

After it's running, Go's concurrency model fits agent workloads naturally. Each goroutine starts with a [2 KB stack](https://go.dev/doc/go1.4#runtime) and [minimal scheduling overhead](https://go.dev/doc/faq#goroutines), so a single instance can multiplex thousands of concurrent streaming requests and tool calls. ADK for Go also includes [built-in A2A server handlers](https://pkg.go.dev/google.golang.org/adk/v2/server/adka2a/v2) and OpenTelemetry tracing out of the box.

### TypeScript

TypeScript erases type annotations when compiling to JavaScript, so runtime reflection isn't an option. Instead, [ADK for TypeScript](https://github.com/google/adk-js/blob/main/core/src/tools/function_tool.ts) pairs with [Zod](https://zod.dev/). You pass a `z.object(...)` schema to the `FunctionTool` function, and TypeScript statically infers the parameter types of your `execute` callback from that single declaration:

code\_block
:   <ListValue: [StructValue([('code', 'import { FunctionTool, LlmAgent } from "@google/adk";\r\nimport { z } from "zod";\r\n\r\nconst getWeatherTool = new FunctionTool({\r\n name: "get\_weather",\r\n description: "Retrieves the current weather report for a city.",\r\n parameters: z.object({\r\n city: z.string().describe("The name of the city."),\r\n }),\r\n execute: async ({ city }) => {\r\n return { status: "success", report: `Sunny and 72F in ${city}.` };\r\n },\r\n});\r\n\r\nexport const rootAgent = new LlmAgent({\r\n name: "weather\_agent",\r\n model: "gemini-3.8-flash",\r\n instruction: "Answer questions about the weather in a city.",\r\n tools: [getWeatherTool],\r\n});'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5400132c90>)])]>

Your runtime input validation, the JSON Schema sent to the model, and your IDE autocomplete inside the `execute` callback all flow from one source of truth.

TypeScript also runs on the ADK 2.0 Graph Workflow engine and ships a [standalone browser bundle](https://github.com/google/adk-js/blob/main/core/src/index_web.ts). Beyond Node.js services, you can run an ADK agent directly in a browser tab using [WebMCP](https://github.com/google/adk-js/blob/main/core/src/tools/webmcp/webmcp_toolset.ts) for page-level tools and Chrome's on-device [Prompt API](https://developer.chrome.com/docs/ai/prompt-api).

### Java

[ADK for Java](https://github.com/google/adk-java/blob/main/tutorials/city-time-weather/src/main/java/com/google/adk/tutorials/CityTimeWeather.java) snaps right in for teams who have standardized on Maven, Gradle, and Spring Boot. You add `@Schema` annotations to method parameters and assemble agents by using a fluent `LlmAgent.builder()` API:

code\_block
:   <ListValue: [StructValue([('code', 'public class WeatherTools {\r\n public static Map<String, String> getWeather(\r\n @Schema(name = "city", description = "The name of the city")\r\n String city) {\r\n return Map.of("status", "success", "report", "Sunny and 72F in " + city);\r\n }\r\n}\r\n\r\nLlmAgent agent = LlmAgent.builder()\r\n .name("weather\_agent")\r\n .model("gemini-3.8-flash")\r\n .instruction("Answer questions about the weather in a city.")\r\n .tools(FunctionTool.create(WeatherTools.class, "getWeather"))\r\n .build();'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5400131250>)])]>

At runtime, the runner streams agent events reactively through [RxJava](https://github.com/ReactiveX/RxJava). For local testing and existing JVM apps, ADK for Java ships a Maven Dev UI plugin alongside first-party bridges for Spring AI and LangChain4j.

### Kotlin

[ADK for Kotlin](https://github.com/google/adk-kotlin/blob/main/examples/src/main/kotlin/com/google/adk/kt/examples/tools/FunctionToolDemoAgent.kt) takes a strong stance on build-time safety. Its [Kotlin Symbol Processing (KSP)](https://kotlinlang.org/docs/ksp-overview.html) compiler plugin reads `@Tool` and `@Param` annotations at build time and emits the tool schema directly into bytecode:

code\_block
:   <ListValue: [StructValue([('code', 'class WeatherTools {\r\n @Tool(\r\n name = "get\_weather",\r\n description = "Retrieves the current weather report for a city.",\r\n )\r\n suspend fun getWeather(\r\n @Param("The name of the city.") city: String\r\n ): Map<String, String> = mapOf("status" to "success", "report" to "Sunny and 72F in $city")\r\n}\r\n\r\nval agent = LlmAgent(\r\n model = Gemini("gemini-3.8-flash"),\r\n name = "weather\_agent",\r\n instruction = Instruction("Answer questions about the weather in a city."),\r\n tools = WeatherTools().generatedTools(),\r\n)'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5400133450>)])]>

If a tool signature uses an unsupported type or declares a default value on a non-nullable parameter, your Gradle build fails immediately instead of breaking in production. Because the `.generatedTools()` function uses zero runtime reflection, it survives [Android R8 shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization).

That zero-reflection design makes it possible to run the entire agent loop locally on Android. It offers JVM server support, including a Spring AI bridge and experimental ADK 2.0 graph workflows. On-device, ADK for Kotlin integrates with [LiteRT-LM](https://ai.google.dev/edge/litert-lm) for tool calling and [ML Kit](https://developers.google.com/ml-kit/genai) (Gemini Nano) for text generation. It also works with Room and AppSearch for local state, and Android AppFunctions for OS-level actions, all without requiring a network connection.

## Choice without compromise

Having five native languages in ADK means you don't have to pick a single runtime for your entire organization. Because every version of ADK speaks MCP and A2A, each component of your system can use the language that fits it best.

What languages have you used to build agents with Google's ADK? Let me know what stack you're running on [X](https://x.com/kweinmeister), [LinkedIn](https://www.linkedin.com/in/karlweinmeister/), or [Bluesky](https://bsky.app/profile/kweinmeister.bsky.social).
