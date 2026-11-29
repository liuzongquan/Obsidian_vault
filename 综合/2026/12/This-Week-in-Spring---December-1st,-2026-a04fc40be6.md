---
title: "This Week in Spring - December 1st, 2026"
source: "Spring Blog"
category: "综合"
score: 62
published: "2026-12-01T08:00:00+08:00"
link: "https://spring.io/blog/2026/12/01/this-week-in-spring-december-1st-2026"
tags: ["Spring AI 2.1", "ChatClient", "Java"]
---

# This Week in Spring - December 1st, 2026

Spring周报汇总，提及Spring AI 2.1为Java开发者带来ChatClient、RAG、工具调用与MCP支持。

[阅读原文](https://spring.io/blog/2026/12/01/this-week-in-spring-december-1st-2026)

## 内容

Hi, Spring fans! As I write this, I am in amazing Australia for the YOW! conference! I got here from San Francisco, landed in Sydney, and then beat feet all the way to Melbourne, the first stop on the tour. It's summertime down here, even though we've all just entered December, the final month of the year(!!), so I'm elated to have the opportunity to connect with amazing people and have amazing conversations in amazing weather! While I was on the 15-hour journey from San Francisco, I read a lot of interesting stuff and am elated to be able to share it with y'all today! So, here we go..

* [Spring AI 2.1 Brings AI to Java Developers](https://lnkd.in/p/gVh-S6WU) - The post says Spring AI 2.1 lets Java developers build AI-powered apps directly in the Spring ecosystem, not just Python developers. It highlights features like ChatClient, RAG, tool calling, session memory, MCP support, and observability. The author frames the release as opening up AI assistants, intelligent search, document Q&A, and agent workflows for Spring Boot developers.
* [Compiled JVM Libraries Weren’t the Main Cost](https://lnkd.in/p/gutuKPMY) - David Parry reports on 99 coding-agent runs testing whether compiled JVM libraries make agents inefficient. He found that agents usually read bytecode cheaply with javap rather than decompiling, and that token usage rose mainly when missing information forced extra turns. He says source absence did increase turns and tokens for one model, and notes a separate issue where one agent repeatedly called a deprecated Commons Codec method.
* [An Introduction to OpenID AuthZEN and authzen-enforcer, a Java SDK | by Hüseyin Akdoğan | Nov, 2026 | Medium](https://hakdogan.medium.com/an-introduction-to-openid-authzen-and-authzen-enforcer-a-java-sdk-933f2122bdd9)
* [Rust 1.100 Ships the Never Type After Ten Years and Five Failed Attempts - InfoQ](https://www.infoq.com/news/2026/11/rust-1-100-never-types/) - Interesting to see that other languages are catching up. You can see this in Kotlin's `Nothing` type.
* [Spring AI Voice I/O with Qxotic](https://lnkd.in/p/gZN3sigE) - Craig Walls shares a Spring AI recipe showing how a JVM-based application can listen and speak using Qxotic, without depending on cloud-hosted AI services. He describes adding text-to-speech and speech-to-text capabilities to Spring AI and Spring Boot apps for local AI workflows.
* [Spring AI 2.1 DecisionModel API Announcement](https://lnkd.in/p/guRHkBuf) - Christian Tzolov announces Spring AI 2.1’s DecisionModel API, which lets developers ask typed yes/no, choice, or score questions and get probabilities back in a single call. He argues this is useful for branching application logic, guardrails, model-as-a-judge, and self-refinement, while chat models remain better for open-ended knowledge and explanations. He also notes support for Ollama, OpenAI, and System One, and highlights a fast local demo running in 29 ms.
* [AI and the Future of IDEs](https://lnkd.in/p/gCEWxZyn) - JetBrains shared a post promoting a recorded live discussion between yours truly and JetBrains CEO Kirill Skrygan about AI, JetBrains IDEs, and the future of development tools. The comments highlight interest in whether IDEs still matter in the AI era and mention ideas like headless IDEs, CLI support, polyglot IDEs, and agentic enterprise development. I think you'd enjoy the discussion. It's *very* interesting!
* [Living Software and Safe Vibe Coding](https://lnkd.in/p/gEuH7A8m) - The post highlights a blog about “personal software” or “living software,” where applications adapt to each user’s needs and preferences. It argues that vibe coding can be safe if built on a solid architecture, with UI code treated as disposable but the underlying system kept robust. The overall point is that people should have far more customized interfaces than developers can manually build and review.
* [BootUI 2.6.0 Release Highlights](https://lnkd.in/p/gE9yfP_K) - Julien Dubois announces BootUI 2.6.0, a local-only developer console for Spring Boot that helps inspect apps, debug slow or failed requests, and provide runtime context to AI coding agents. The release improves recorded-request investigation, advisor accuracy, GitHub views, and CLI upgrade safety. He also asks users to share anonymous feedback because BootUI collects no usage telemetry.
* [Building a HelpDesk App with Spring Boot](https://lnkd.in/p/g7YHWGkP) - This is a LinkedIn post where Siva Prasad Reddy K says he built a HelpDesk app using Spring Boot, Thymeleaf, and Shadleaf. He credits Shadleaf’s layouts and components as especially helpful and praises Wim Deblauwe for the work. The post is tagged with Java, Spring Boot, and Spring AI.
