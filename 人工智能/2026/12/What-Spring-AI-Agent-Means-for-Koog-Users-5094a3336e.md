---
title: "What Spring AI Agent Means for Koog Users"
source: "The JetBrains Blog"
category: "人工智能"
score: 80
published: "2026-12-03T17:15:39+08:00"
link: "https://blog.jetbrains.com/kotlin/2026/12/what-spring-ai-agent-means-for-koog-users/"
tags: ["Koog", "Spring AI Agent", "迁移"]
---

# What Spring AI Agent Means for Koog Users

JetBrains说明Koog核心思想将由Spring AI Agent延续，Koog不再新增功能但保持开源与兼容。

[阅读原文](https://blog.jetbrains.com/kotlin/2026/12/what-spring-ai-agent-means-for-koog-users/)

## 内容

We introduced [Koog](https://www.jetbrains.com/koog/) in May 2025 as an open-source framework for building intelligent, autonomous AI agents on the JVM. Since then, many teams have adopted it for its type safety, graph-based workflows, and enterprise reliability.

Today, we’re announcing that Koog’s core ideas will continue to live on and evolve in [Spring AI Agent](https://github.com/spring-projects-experimental/spring-ai-agent) – a new framework for building AI agents in Java and Kotlin inside Spring Boot applications, developed by the Spring team in strategic collaboration with JetBrains.

Most teams running Koog in production today use Spring. With Spring AI Agent, they can continue to model workflows as type-safe graphs, giving us confidence in it as Koog’s successor.

Since Spring AI Agent covers the same core use cases directly inside the Spring ecosystem, Koog won’t receive new features going forward. Koog v1 remains open-source under the Apache 2.0 license and available on Maven Central. [Our commitment from May 2026](https://blog.jetbrains.com/ai/2026/05/koog-1-0-is-out-stable-core-better-interop-and-multiplatform-observability/) that there will be no breaking changes in stable modules for at least one year still holds. Your existing Koog applications will continue to work, and you are not forced to migrate. However, since Koog won’t receive new features, we suggest planning your next steps in advance.

Below, we explain what this means for your projects.

## **If you build with Spring**

You don’t need to change anything in your Koog projects today, but if you want active feature development, you will benefit from migrating once Spring AI Agent reaches its stable release in May 2027. We will publish agent skills in Q1 2027 to help you automate the transition. If you’re starting a new Spring project, [try the experimental release](https://github.com/spring-projects-experimental/spring-ai-agent) and share your Kotlin experience in the *[#spring-ai-agent](https://kotlinlang.slack.com/archives/C0CP6C0AV7E)* channel on the Kotlin Slack ([get an invite here](https://surveys.jetbrains.com/s3/kotlin-slack-sign-up)) to help shape Spring AI Agent’s Kotlin DSL.

### What carries over and what changes

Spring AI Agent is a new library, not Koog under a different name, so migrating an existing Koog application will require rewriting parts of your agent layer. Here is how the core areas compare in today’s experimental release:

* **Architecture and infrastructure:** Your mental model of typed graphs and subgraphs carries over. Spring AI Agent already has many of Koog’s capabilities, including multimodality, structured outputs, prompt and client-side caching, chat memory, MCP, and OpenTelemetry, though their APIs and configuration look different.
* **Kotlin experience:** Today’s experimental release is written in Java and uses fluent builders, which you can use from Kotlin right away. It also comes with Kotlin extensions, which take reified type parameters in most places where the Java API needs a class, as well as a Kotlin DSL for building graph agents. We plan to add more Kotlin extensions and DSLs to make Spring AI Agent feel natural in Kotlin.

The Spring AI team doesn’t aim to support every Koog feature, but it does want to hear about major use cases that aren’t covered yet. If something you rely on is missing, let the team know by opening an [issue](https://github.com/spring-projects-experimental/spring-ai-agent/issues) in the Spring AI Agent repository.

## **If you build with Ktor**

If you’re starting a new Ktor project or need ongoing feature development, Ktor’s flexibility makes it easy to integrate with any library or SDK. Since Ktor is primarily used on the JVM for server-side applications, various strong alternatives to Koog are available. [LangChain4j](https://github.com/langchain4j/langchain4j) can be used for simple agents, and [LangGraph4j](https://github.com/langgraph4j/langgraph4j) enables graph engineering for agentic workflows on the JVM. Additionally, [Google’s Agentic Development Kit](https://github.com/google/adk-kotlin) is also a strong option, though it does not offer a graph-based approach.

Currently the Ktor team’s focus is improving the Ktor framework, especially with respect to performance and security. We’re also considering whether Ktor-specific extensions or plugins are needed to make the integrations listed above work better, and we’d welcome your feedback.Please help us decide where to put our efforts by [completing this survey](https://surveys.jetbrains.com/s3/Tell-us-how-you-re-using-Koog) and sharing your AI use cases and thoughts. A more general Ktor survey will follow in Q1 2027.

## **If you build Kotlin Multiplatform or Android apps**

We know this is disappointing if you chose Koog specifically for its multiplatform or Android support. We don’t have a direct replacement yet, and few mature agent libraries run purely from shared KMP code today. Even so, if you’re starting a new project or looking for actively maintained options, you have several paths depending on your architecture:

* **Apps backed by a server:** Run Spring AI Agent on the JVM and connect your client over HTTP or MCP (the Kotlin MCP SDK remains multiplatform).
* **Android-only apps:** Consider [Google’s Agent Development Kit (ADK) for Kotlin](https://github.com/google/adk-kotlin), which supports both on-device and cloud models.
* **KMP apps via platform SDKs:** While not callable directly from common Kotlin sources, tools like [RunAnywhere](https://github.com/RunanywhereAI/runanywhere-sdks), [Firebase AI Logic](https://firebase.google.com/products/firebase-ai-logic), [Google LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM), and [ML Kit](https://developers.google.com/ml-kit) offer native integrations across Android, iOS (Swift), and web. [Apple’s Foundation Models](https://developer.apple.com/documentation/foundationmodels) offer an alternative for iOS and other Apple platforms.
* **On-device agents in shared KMP code:** [Llamatik](https://github.com/llamatik/Llamatik) is an emerging open-source KMP library built around llama.cpp that provides a shared Kotlin API for local models and on-device agent workflows.

## **Not on Spring? Tell us what you’re missing**

If you use Koog in a Ktor, Kotlin Multiplatform or Android app, or were planning to use it, fill out [this survey](https://surveys.jetbrains.com/s3/Tell-us-how-you-re-using-Koog). Your input will help us understand what you’re building, what’s missing from the current ecosystem, and how we should weigh our options going forward.

If you run Koog in production and want to discuss your setup early, join the conversation in the [*#koog-agentic-framework*](https://kotlinlang.slack.com/archives/C08SLB97W23) channel on the Kotlin Slack ([get an invite here](https://surveys.jetbrains.com/s3/kotlin-slack-sign-up)).

Thank you for using Koog and sharing your experiences and success stories along the way. It has been genuinely rewarding to see what you’ve built, and we’ll keep you updated as we have more news about the migration agent skills, Kotlin support in Spring AI Agent, and the future of agent development in the Kotlin ecosystem.
