---
title: "Kotlin Toolchain 0.14: Agentic Development and iOS Publishing"
source: "The JetBrains Blog"
category: "人工智能"
score: 70
published: "2026-11-17T23:25:05+08:00"
link: "https://blog.jetbrains.com/kotlin/2026/11/kotlin-toolchain-0-14-agentic-development-and-ios-publishing/"
tags: ["Kotlin Toolchain", "TestFlight发布", "Agentic开发"]
---

# Kotlin Toolchain 0.14: Agentic Development and iOS Publishing

JetBrains发布Kotlin Toolchain 0.14，新增kotlin publish testflight一键发布iOS应用，并改进AI Agent协作开发流程。

[阅读原文](https://blog.jetbrains.com/kotlin/2026/11/kotlin-toolchain-0-14-agentic-development-and-ios-publishing/)

## 内容

The Kotlin Toolchain helps you build and ship multiplatform apps faster, with less setup and configuration. Its CLI provides a unified workflow for building, running, testing, and publishing apps for Android, iOS, desktop, and web, whether you’re developing with AI agents or writing code yourself.  
  
Kotlin Toolchain 0.14 makes it easier to publish iOS apps to TestFlight and brings improvements to agentic development workflows, along with several other enhancements.

[Install Kotlin Toolchain](https://kotlin-toolchain.org/latest/ "Install Kotlin Toolchain")

Or try this prompt in your favorite agent:

Create a new Kotlin Multiplatform app for Android, iOS, desktop, and web with the Kotlin Toolchain CLI (https://kotlin-toolchain.org/latest).

Copy

*To access the latest Kotlin Toolchain features from your IDE, use [IntelliJ IDEA 2026.2.4](https://www.jetbrains.com/idea/) (or newer) or Android Studio Rabbit 1 | 2026.2.1 (or newer). Make sure the latest version of the [Kotlin Toolchain plugin](https://plugins.jetbrains.com/plugin/31850-kotlin-toolchain) is installed.*

## **iOS application publishing**

You can now publish iOS apps using the `kotlin publish testflight` command.  
This launches an easy publishing flow that guides you through most of the setup and steps required to publish a new application to TestFlight for the first time. After the first publication, you can publish updates automatically using the same command.  
  
The command will ask for an App Store Connect access token (Apple Developer Program membership is required, as usual), which is a standard way to authorize automations to publish applications in App Store Connect. We never save the private key itself or ask for Apple ID credentials.

[](https://blog.jetbrains.com/wp-content/uploads/2026/11/video1_testflight_fixed.mov)

Note that you can also still access an Xcode project and use that to set up publishing with manual signing and other advanced options, if necessary.

For more information see the [documentation](https://kotlin-toolchain.org/0.14/user-guide/publishing/ios-application/).

## **Agentic workflows support**

The Kotlin CLI wizard now helps configure agents by generating relevant files in your project, such as MCP server configuration and an `AGENTS.md` file. These files provide general recommendations for agents to help them act more accurately and reduce the development feedback loop.

We also added Kotlin Toolchain skills as part of the [Kotlin agent skills](https://www.skills.sh/kotlin/kotlin-agent-skills) collection.

To install the skills, run in your terminal:

```
npx skills add kotlin/kotlin-agent-skills
```

Our [AI evals](https://github.com/JetBrains/kotlin-toolchain/tree/8f64e5c40ef20eae068e562bf3744815d51ba131/ai-evals/results#readme) show that using these skills helps to reduce the token consumption of working with Kotlin Toolchain-based projects.

[](https://blog.jetbrains.com/wp-content/uploads/2026/11/video2_ultrafriendly.mov)

## **Error and warning visibility in templates in the IDE**

Now, when a module has errors or warnings originating from the template application, the IDE displays the problem both at its source and the template application.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/templates1.png)

If a template issue only arises upon application (e.g., via module dependency conflicts), the template message includes a hint specifying when it occurs.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/templates2.png)

## **Java 8+ API desugaring for Android**

Android’s [core library desugaring](https://developer.android.com/studio/write/java8-support-table) is now supported natively by the Kotlin Toolchain: a single `desugaring: enabled` line in `module.yaml` turns it on, with the desugaring library itself overridable via the `library` option. See the [settings reference](https://kotlin-toolchain.org/0.14/reference/module/?h=desugaring#settingsandroiddesugaring) for more details.

## **Customizable external tool download URLs**

The Kotlin Toolchain downloads the external tools it needs under the hood, and every location it downloads from is now [documented](https://kotlin-toolchain.org/0.14/cli/provisioning/#customizing-download-urls) and overridable with an environment variable. This makes it possible to route all downloads through internal mirrors, whether to comply with corporate network policies or to avoid Maven Central’s rate limits.

## **Dependency resolution optimization**

The first import of a project – the one where every dependency has to be resolved and downloaded from the network – just got significantly faster. According to our benchmarks, importing the Kotlin Toolchain project itself without caches is now more than 3x faster. The updated resolver makes fewer unnecessary requests to repositories, downloads more dependencies in parallel, and still ensures that all downloaded files are valid.

## **Install Kotlin Toolchain 0.14.0**

Ready to start building with the Kotlin Toolchain?

Check out our [Getting started](https://kotlin-toolchain.org/latest/getting-started/) guide to dive into code examples, tutorials, or explore the comprehensive user guide to learn more.

[Install Kotlin Toolchain](https://kotlin-toolchain.org/latest/ "Install Kotlin Toolchain")

Or try this prompt in your favorite agent:

Create a new Kotlin Multiplatform app for Android, iOS, desktop, and web with the Kotlin Toolchain CLI (https://kotlin-toolchain.org/latest).

Copy

## **Share your feedback**

Have feedback or ideas? Join the conversation in the [#kotlin-toolchain Slack channel](https://slack-chats.kotlinlang.org/c/kotlin-toolchain) (get invite: [kotl.in/slack](https://kotl.in/slack)) or share your suggestions and ideas in [JetBrains YouTrack](https://youtrack.jetbrains.com/issues/KTC). Your input and use cases help shape the future of the Kotlin Toolchain!
