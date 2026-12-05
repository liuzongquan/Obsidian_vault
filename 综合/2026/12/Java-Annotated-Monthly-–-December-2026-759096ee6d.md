---
title: "Java Annotated Monthly – December 2026"
source: "The IntelliJ IDEA Blog"
category: "综合"
score: 64
published: "2026-12-05T16:07:44+08:00"
link: "https://blog.jetbrains.com/idea/2026/12/java-annotated-monthly-december-2026/"
tags: ["Java月刊", "Agent Harness", "JetBrains"]
---

# Java Annotated Monthly – December 2026

JetBrains发布12月Java月度简报，汇总安全补丁、JDK 28与Kotlin更新及AI编码实践。

[阅读原文](https://blog.jetbrains.com/idea/2026/12/java-annotated-monthly-december-2026/)

## 内容

November kept the Java world on its toes, with a security scare that had everyone patching, a fresh IntelliJ IDEA release, more JDK 28 news, new tutorials, Kotlin updates, and plenty of AI experiments. We’ve gathered the best of it in one place, so you can skip the scrolling and get straight to the good stuff. To top it all off, [Siva Katamreddy](https://www.sivalabs.in/) joins us as this month’s featured guest.

Let’s go!

## Featured Content

![](https://blog.jetbrains.com/wp-content/uploads/2026/12/Siva.webp)

#### Siva Katamreddy

Siva is a Developer Advocate at JetBrains with 20 years of experience in building scalable distributed enterprise applications. He has strong hands-on experience in building Cloud Native applications using the Java platform. He is a published author who loves to share his knowledge on his blog <https://sivalabs.in> and YouTube channel <https://www.youtube.com/sivalabs>.

Most developers now use AI coding agents every day. The big question is how to get good results from them every time. A big part of the answer is the harness: the guidelines, conventions, tests, and guardrails around your codebase that steer an agent toward the right output. I have written and recorded a few things on this topic:

* [Harness Engineering for Java and Spring Boot Applications](https://www.sivalabs.in/blog/harness-engineering-for-java-and-spring-boot-applications/) explains how to build a harness for Java and Spring Boot projects.
* [My AI Agentic Workflow](https://www.sivalabs.in/blog/my-ai-agentic-workflow/) shares how I use AI agents in my day-to-day development.
* [Building with AI Agents: From Idea to Production](https://www.youtube.com/watch?v=tmMwM1c8PAc&list=PLCEjJRnaDdtI) is a 10-part video series that walks through building an application with AI agents covering Agent Skills, Agent Harness, MCP, and Spec Driven Development.

To put these ideas into practice, I built [progen](https://github.com/sivaprasadreddy/progen). It is a CLI and desktop application that generates Spring Boot projects that follow best practices and come with the harness already baked in.

If you build AI-powered applications on the JVM, there is good news: [Spring AI 2.1.0 GA has been released](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now). One feature worth a look is human-in-the-loop support for tool calls. [Human in the Loop with Spring AI 2.1: Tool Calls That Survive a Restart](https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume) shows how to pause a tool call until a person approves it and then resume it later, even after the application restarts.

AI agents now run in many different tools, so it helps when they all speak a common language.

* [What ACP Is, and Why It Matters](https://blog.pollack.ai/what-acp-is-and-why-it-matters/) is a great introduction to the Agent Client Protocol (ACP), a standard way for editors, IDEs, and AI agents to talk to each other.
* Because of ACP, [JetBrains Air](https://www.jetbrains.com/air/) can work with a wide range of ACP-compliant AI agents. You can pick the agent you like and use it in Air.

Beyond AI, a few more tools caught my attention this month:

* **mise:** If you juggle multiple JDKs, build tools, and CLIs across projects, my video [mise: One Tool To Rule Them All](https://www.youtube.com/watch?v=Wy4pfglazFg) shows how mise can manage all of them and act as a task runner.
* **AWS Emulator:** AWS has released its own [AWS Emulator](https://github.com/aws/aws-emulator) for local development and testing, with support for a wide range of AWS services.
* **Shadleaf:** If you build server-side rendered applications with Spring Boot and Thymeleaf, [Shadleaf](https://shadleaf.dev/) offers UI components to build modern-looking interfaces without leaving Thymeleaf.

## **Java News**

Catch up on the latest updates:

* Java News Roundup [1](https://www.infoq.com/news/2026/11/java-news-roundup-nov02-2026/), [2](https://www.infoq.com/news/2026/11/java-news-roundup-nov09-2026/), [3](https://www.infoq.com/news/2026/11/java-news-roundup-nov16-2026/), 4
* [JavaOne 2027 & Java 28 Value Objects – Inside Java Newsletter](https://inside.java/2026/11/21/inside-java-newsletter/)
* [Adaptive Heap Sizing + Numeric Conversion + Primitive Patterns – Inside Java Newscast #117](https://inside.java/newscast/117/)
* [JavaFX Links of November 2026](https://foojay.io/today/javafx-links-of-november-2026/)

* [JDK 28: jlink strip-debug Plugin Filters External Debug Symbols – Quality Outreach Heads-up](https://inside.java/2026/11/30/quality-heads-up/)
* [JDK 28: New jlink Security Properties Plugin – Quality Outreach Heads-up](https://inside.java/2026/11/25/quality-heads-up/)
* [JEP 545 Moves ZGC Memory Preparation off the Startup Path in JDK 28](https://www.infoq.com/news/2026/11/jep-545-jdk-28/)
* [JEP targeted to JDK 28: 547: Lazy Constants (4th Preview)](https://inside.java/2026/11/20/jep547-target-jdk28/)
* [Java 27: What’s New?](https://foojay.io/today/java-27-whats-new/)
* [Withdrawing the Primitive Patterns Preview Feature](https://inside.java/2026/11/11/withdraw-primitive-patterns-preview/)

* [Java4Shell Vulnerability: Update Your JetBrains IDEs, ReSharper, .NET Tools, Toolbox App, and Gateway Now](https://blog.jetbrains.com/security/2026/11/java4shell-vulnerability/)
* [Java4Shell: Are We Exposed? And What It Tells Us About What’s Coming](https://foojay.io/today/java4shell-are-we-exposed/)
* [Java4Shell From the JVM Side: Is Your Service Running the Vulnerable Base64 Intrinsic?](https://foojay.io/today/java4shell-jvm-base64-intrinsic/)
* [Do You Know Which Java Build You Are Running?](https://foojay.io/today/which-java-build-are-you-running/)

## **Java Tutorials and Tips**

Practical guides, clever shortcuts, and fresh ideas to help you understand Java better:

* [Episode 76 “Java in the Age of AI” [AtA]](https://inside.java/podcast/76/)
* [Getting more out of Maven – JFall 2026: Andres Almiray and Marit van Dijk](https://www.youtube.com/watch?v=Sytlr_HS7pQ)
* [Teaching a new dog old tricks give the agent a debugger](https://www.youtube.com/watch?v=v0W6lwncJvQ) – [JFall 2026: Anton Arhipov](https://www.youtube.com/watch?v=v0W6lwncJvQ)
* [Evolving the Java Language: An Inside Perspective](https://inside.java/2026/11/23/evolving-java-language/)
* [Why It Takes 3000 Commits to Bring Valhalla’s Value Objects to the JDK](https://inside.java/2026/11/16/devoxxbelgium-valhalla-value-objects/)
* [A Bootiful Podcast: Atomikos founder Guy Pardon on distributed transactions, data integrity, and more](https://spring.io/blog/2026/11/12/a-bootiful-podcast-guy-pardon)
* [Java and the Next Generation of Programming Models](https://inside.java/2026/11/08/devoxxbelgium-java-next-programming-models/)
* [Episode 74: Ask the Architects at Devoxx](https://inside.java/2026/11/05/podcast-074/)
* [Project Detroit: From Foreign Libraries to Foreign Language Runtimes](https://inside.java/2026/11/04/devoxxbelgium-project-detroit/)
* [Advanced Accessibility in JavaFX](https://inside.java/2026/11/24/advanced-a11y-javafx-tutorial/)

* [The G1 Garbage Collector](https://inside.java/2026/11/10/g1gc-tutorial/)
* [A Valhalla Ticker in One int](https://inside.java/2026/11/09/inside-java-ticker-value-class/)

* [No-Boilerplate, Warning-Free and Reproducible Builds on Maven 4](https://foojay.io/today/no-boilerplate-maven-4-builds/)
* [Exactly-Once Stream Processing With Apache Flink](https://dzone.com/articles/apache-flink-exactly-once)
* [Finally final: embracing JEP 500](https://foojay.io/today/finally-final-embracing-jep-500/)
* [Integration Testing With MongoDB in Java: Finding the @Sql Equivalent With Liquibase/Flyway or Jamolingo](https://dzone.com/articles/integration-testing-mongodb-java)
* [Feature Toggles in Java, Without the If-Else](https://foojay.io/today/feature-toggles-in-java-without-the-if-else/)
* [Building a full-stack web app using only Java, in 5 small classes](https://foojay.io/today/build-full-stack-web-app-in-java-with-webforj/)
* [Ahead-of-Time Method Profiling: Method Profiles in the AOT Cache (JEP 515)](https://foojay.io/today/ahead-of-time-method-profiling/)
* [An Introduction to JSR 381, the Java Visual Recognition API](https://foojay.io/today/jsr-381-java-visual-recognition-api/)
* [Who Is Actually Turning Your Java Object Into JSON?](https://foojay.io/today/who-is-actually-turning-your-java-object-into-json/)
* [Comparing Java Formatters: Why Open Java Format Is My New Favorite](https://glaforge.dev/posts/2026/11/09/comparing-java-formatters-why-open-java-format-is-my-new-favorite/)
* [5 JVM Heap OOM Patterns You Can Reproduce on Your Laptop](https://foojay.io/today/5-jvm-heap-oom-patterns/)
* [Reading GC Logs: Memory Leak or Undersized Heap?](https://dzone.com/articles/reading-gc-logs)
* [How I got a thread dump from a timed-out GitHub Actions test](https://foojay.io/today/how-i-got-a-thread-dump-from-a-timed-out-github-actions-test/)
* [Checking Module Boundaries in a Java Monolith](https://foojay.io/today/enforce-java-module-boundaries-with-modulith-rules/)
* [Setting Up a DuckDB Quack Server: A Hello World](https://foojay.io/today/duckdb-quack-server-hello-world/)
* [The tests passed. The feature had never worked.](https://foojay.io/today/the-tests-passed-the-feature-had-never-worked/)
* [Java 27 Makes G1 the Default Everywhere: How to Test Your Small Containers Before You Upgrade](https://dzone.com/articles/jdk-g1-garbage-collector)

## **Kotlin Corner**

Explore what’s new in Kotlin, sharpen your skills, and put your knowledge into practice:

* [Introducing the Kotlin Security Newsletter](https://blog.jetbrains.com/kotlin/2026/11/introducing-the-kotlin-security-newsletter/)
* [Advent of Code 2026: ‘Tis the Season to Code in Kotlin](https://blog.jetbrains.com/kotlin/2026/11/advent-of-code-2026-in-kotlin/)
* [Kotlin Heroes: Episode 15 – Anniversary Edition](https://blog.jetbrains.com/kotlin/2026/11/kotlin-heroes-episode-15-anniversary-edition/)
* [Kotlin Benchmark 2.0: How AI Coding Agents Handle Harder Tasks and Closed-Source Code](https://blog.jetbrains.com/kotlin/2026/11/kotlin-benchmark-2-0-how-ai-coding-agents-handle-harder-tasks-and-closed-source-code/)
* [Kotlin Toolchain 0.14: Agentic Development and iOS Publishing](https://blog.jetbrains.com/kotlin/2026/11/kotlin-toolchain-0-14-agentic-development-and-ios-publishing/)
* [Pitching Kotlin: An Engineering Leader’s Guide to Legacy Modernization](https://dzone.com/articles/enterprise-kotlin-migration)
* [Evaluating ADK Java and Kotlin Agents with Dokimos](https://glaforge.dev/posts/2026/11/12/evaluating-adk-java-and-kotlin-agents-with-dokimos/)
* [The Kotlin Multiplatform Contest Is Open: Win a Trip to KotlinConf](https://blog.jetbrains.com/kotlin/2026/11/kotlin-multiplatform-contest-2027/)

## **AI**

Explore smarter AI workflows and see how they reshape development:

* [How Netflix Made AI Coding Agents More Efficient with JetBrains IDE Intelligence](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/)
* [Foojay Podcast #106: Are We Still Writing Code? How AI Changes the Way Java](https://foojay.io/today/foojay-podcast-106/)
* [What’s New in IntelliJ IDEA and AIR with Anton Arhipov](https://spring.io/blog/2026/11/16/spring-office-hours-podcast-S5E30)

* [Transforming JVM Memory Troubleshooting: AI Agents and LangChain4j in Action](https://inside.java/2026/11/29/jvm-memory-debugging/)
* [When an agent dies after saying yes](https://foojay.io/today/when-an-agent-dies-after-saying-yes/)
* [Beyond Semantic Similarity: Designing Two-Stage RAG With Java](https://dzone.com/articles/two-stage-rag-java)
* [Human in the Loop with Spring AI 2.1: Tool Calls That Survive a Restart](https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume)
* [Skills across coding assistants](https://foojay.io/today/skills-across-coding-assistants/)
* [What ACP Is and Why It Matters](https://blog.pollack.ai/what-acp-is-and-why-it-matters/)
* [GitHub Copilot is now available in JetBrains Air](https://github.blog/changelog/2026-11-03-github-copilot-is-now-available-in-jetbrains-air/)
* [No Quote, No Claim: Making an LLM Show Its Sources in Java](https://foojay.io/today/verified-match-explanations-spring-ai/)
* [Context Is a Budget: What Changed in Our Team’s Process When We Started Using AI Coding Agents](https://foojay.io/today/context-is-a-budget-ai-coding-agents-team-process/)
* [Vibe Coding, Meet Reality](https://medium.com/@springrod/vibe-coding-meet-reality-0fb1e4e04053)

* [On reviewing AI-generated code](https://foojay.io/today/reviewing-ai-generated-code/)
* [Producing Healthy Code with Artificial Intelligence Costs Fewer Tokens](https://www.infoq.com/news/2026/11/healthy-code-AI-tokens/)
* [One Does Not Simply Vibe-Code My Executor](https://foojay.io/today/one-does-not-simply-vibe-code-my-executor/)
* [Doing The Right Thing: Accountability In The Age Of AI Coding](https://www.infoq.com/podcasts/accountability-age-ai-coding-summary/)
* [Article: Agentic AI Architecture: Current Challenges and Future Opportunities](https://www.infoq.com/articles/agentic-ai-architecture-challenges-opportunities/)

## **Languages, Frameworks, Libraries, and Technologies**

Look beyond Java, Kotlin, and AI. There’s plenty more happening across development:

* This Week in Spring: [December 1](https://spring.io/blog/2026/12/01/this-week-in-spring-december-1st-2026), [November 18](https://spring.io/blog/2026/11/18/this-week-in-spring-november-18th-2026), [November 3](https://spring.io/blog/2026/11/03/this-week-in-spring-november-3rd-2026)
* [Spring Boot JPA vs JDBC: How Much Can a Small App Save?](https://foojay.io/today/spring-boot-jpa-vs-jdbc/)
* [Spring Config Import Demystified](https://foojay.io/today/spring-config-import-demystified/)
* [Spring Boot’s Hidden Secret for Configuration: EnvironmentPostProcessor](https://dzone.com/articles/spring-boot-environment-post-processor)
* [Announcing a New Home for Spring for Apache Pulsar](https://spring.io/blog/2026/11/10/spring-pulsar-new-home-asf)
* [How to use PostgreSQL pgvector with JPA, Hibernate, and Spring AI](https://vladmihalcea.com/postgresql-pgvector-jpa-hibernate-spring-ai/)
* [When Postgres is the wrong place to traverse the graph](https://foojay.io/today/when-postgres-is-the-wrong-place-to-traverse-the-graph/)
* [Reactive Messaging on Quarkus](https://foojay.io/today/reactive-messaging-on-quarkus/)
* [Build a GitHub Contribution City With Java and Quarkus](https://dzone.com/articles/build-a-github-contribution-city-with-java-and-qua)

## **Conferences and Events**

Plan your education sessions and networking, both online and offline:

* [JavaFest Bangalore](https://dev.events/meetups/java), Bangalore, India, December 5
* [QCon AI New York 2026](https://www.infoq.com/news/2026/11/qcon-ai-newyork-2026-program/)m New York, USA, December 15–16

* [Advent of Code 2026: ‘Tis the Season to Code in Kotlin](https://blog.jetbrains.com/kotlin/2026/11/advent-of-code-2026-in-kotlin/) – starts December 1
* [The Kotlin Multiplatform Contest Is Open: Win a Trip to KotlinConf](https://blog.jetbrains.com/kotlin/2026/11/kotlin-multiplatform-contest-2027/)
* [Show US What You’re Proud Of](https://foojay.io/today/passion-project-contest/) – Foojay’s passion project contest

## **Culture and Community**

Learn more about what is shaping the developer community:

* [Learning Out Loud (Under Near-Existential Pressure)](https://www.infoq.com/presentations/ai-engineering-culture/)
* [No Programmer Knows Everything](https://foojay.io/today/no-programmer-knows-everything/)
* [I Trained a Neural Net to Play Pokémon](https://foojay.io/today/i-trained-a-neural-net-to-play-pokemon/)
* [The Influence Toolkit](https://www.infoq.com/presentations/bbc-software-architecture-influence/)
* [Technical Debt is Social; it is the Price of Learning by Doing](https://www.infoq.com/news/2026/11/tech-debt-learning-doing/)
* [Where Does The Experience Come From?](https://foojay.io/today/bcn-where-does-experience-come-from/)
* [Becoming a Better Writer](https://newsletter.pragmaticengineer.com/p/becoming-a-better-writer)
* [Java and The Infinite Game](http://hollycummins.com/java-and-the-infinite-game/)

## **And Finally…**

Check out what’s new in IntelliJ IDEA this November:

* [What’s New in IntelliJ IDEA 2026.3](https://blog.jetbrains.com/idea/2026/11/whats-new-in-intellij-idea-2026-3/)
* [What’s fixed in IntelliJ IDEA 2026.3](https://blog.jetbrains.com/idea/2026/11/whats-fixed-in-intellij-idea-2026-3/)
* [Forrester Consulting Finds IntelliJ IDEA Delivered 155% ROI and Highlights Open Approach to AI](https://blog.jetbrains.com/idea/2026/11/forrester-consulting-finds-intellij-idea-delivered-155-roi-and-highlights-open-approach-to-ai/)
* [GitHub Copilot is now available in JetBrains Air](https://github.blog/changelog/2026-11-03-github-copilot-is-now-available-in-jetbrains-air/)
* [Where Did the Saved Bytes Go? Compact Object Headers in IntelliJ IDEA](https://blog.jetbrains.com/idea/2026/11/where-did-the-saved-bytes-go-compact-object-headers-in-intellij-idea/)

That’s it for today! We’re always collecting ideas for the next Java Annotated Monthly – send us your suggestions via [email](https://mail.google.com/mail/u/0/?fs=1&tf=cm&source=mailto&to=JAM@jetbrains.com) or [X](https://x.com/intellijidea?ref_src=twsrc%5Egoogle%7Ctwcamp%5Eserp%7Ctwgr%5Eauthor) by December 20. Don’t forget to check out our archive of [past JAM issues](https://www.jetbrains.com/lp/jam/) for any articles you might have missed!
