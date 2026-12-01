---
title: "GoLand 智能功能现已登陆 Cursor 和 VS Code"
source: "The JetBrains Blog"
category: "人工智能"
score: 66
published: "2026-12-01T15:45:29+08:00"
link: "https://blog.jetbrains.com/go/2026/12/01/go-by-goland-public-preview-2/"
tags: ["Go by GoLand", "LSP", "Cursor"]
---

# GoLand 智能功能现已登陆 Cursor 和 VS Code

JetBrains 发布面向 VS Code 系编辑器的 Go 语言服务器公开预览版，提供导航、重构与调试。

[阅读原文](https://blog.jetbrains.com/go/2026/12/01/go-by-goland-public-preview-2/)

## 内容

如果能在 IDE 之外、跨多个开发环境使用 GoLand 的语言智能功能，会怎样？今天，我们迈出了实现这一愿景的第一步：推出 Go by GoLand LSP 的公开预览版。这是一款面向 VS Code 系编辑器（包括 Cursor）的扩展。它将 GoLand 的智能功能带到 IntelliJ Platform 之外，让所有开发者都能使用，无论他们采用何种工作流。在本文中，我们将介绍 Go by GoLand LSP 是什么、为什么现在发布它，以及未来有哪些规划。

Go by GoLand 是一款面向 VS Code 系编辑器的扩展，基于语言服务器协议和调试适配器协议（LSP 和 DAP）构建。这些开放协议让代码编辑器和智能体能够使用特定语言的编辑与调试功能，而不受某个特定开发环境的限制。这样一来，开发者便能在 VS Code 这样的通用编辑器中，享受来自 GoLand 等专用 IDE 的语言智能功能和工具。

此次公开预览为免费 Beta 版本，提供 GoLand 的部分功能（详见下文“*[本次预览版支持的功能](https://blog.jetbrains.com/go/2026/11/25/go-by-goland-public-preview/#what-you-can-do-in-this-preview)*”）。我们将其公开发布，希望收集您对其性能的反馈并了解功能需求，从而继续根据您的实际需要推进项目。

## 代码并非只发生在一个地方

随着新工具和工作流不断涌现，开发工作也越来越分散在不同环境中。2026 年，几乎所有 Go 开发者（98.2%）都会使用编码智能体1，其中 82% 会在两种或更多环境中与智能体协作：IDE、终端或远程云环境1。

我们已经看到开发正在转向智能体驱动模式，但有一点我们相信从未改变，也不会改变：最终代码仍由开发者掌控并负责。只有 8% 的 Go 开发者很少或从不审查 AI 生成的代码1。对于会审查代码的开发者而言，强大的语言支持依然不可或缺，而对 Go 的深入理解在此时尤为重要。

多年来，GoLand 凭借出色的全项目搜索、索引、重构和调试功能广受认可，尤其是在大型代码库和单一代码仓中。随着这些功能对浏览和理解自己负责的代码日益重要，我们相信所有开发者都应该能使用它们，无论身处何种开发环境。

因此，我们希望把 GoLand 的智能功能带到 IntelliJ Platform 之外。让其首先支持 VS Code 系编辑器，正是这段旅程的第一步。

## 理解整个项目

JetBrains，尤其是 Go Ecosystem 团队，在服务大型代码库或包含数百万行代码的单一代码仓客户方面拥有丰富经验。在这类场景中，GoLand 的价值最为突出。开发 Go by GoLand LSP 时，我们专注于自己最擅长的领域：在不过度消耗资源的前提下，为各种规模的项目提供可靠且足够快速的体验。

我们的 LSP 会将项目作为一个整体进行分析，而不是将其切割成孤立片段，因此可以提供关于项目及其上下文的完整信息。

我们在一个包含近 9300 万行代码、横跨 34 个模块的代码仓中对 LSP 进行了基准测试。其规模是 Linux 内核的两倍多。在测试中，跳转到定义几乎瞬间完成，只需 11 ms，比 60 Hz 显示器显示一帧的时间还短。在所有 34 个模块中查找每个实现耗时 13 秒，服务器全程占用 833 MiB 内存，约相当于 16 GB 笔记本电脑内存的 5%。

我们仍在持续衡量并改进 LSP 的基准测试表现。

## 本次预览版支持的功能

这是 Go by GoLand LSP 的首个公开预览版，目前功能仍然有限。我们将在后续构建版本中加入更多功能。我们依靠[您的反馈](https://blog.jetbrains.com/go/2026/11/25/go-by-goland-public-preview/#help-us-decide-what-comes-next)来了解哪些功能对您最有帮助，以便确定优先级。

目前，LSP 支持：

* **代码导航**：跳转到定义和实现，查找所有用法，并浏览整个项目的调用层次结构和类型层次结构。
* **代码分析**：通过检查（包括数据流分析）发现问题，并应用快速修复。
* **重构**：在整个代码库中安全地重命名和移动符号。
* **运行**：构建和运行 Go 软件包，并保存启动配置供以后重复运行。
* **调试**：设置断点、逐步执行代码并检查变量。
* **测试**：直接在编辑器中运行和调试测试。
* **签名帮助**：输入时获取建议，并在填写实参时查看调用参数。
* **悬停文档**：将鼠标悬停在符号上即可阅读其文档，无需离开代码。
* **代码补全**：获取引用、导入路径、软件包名称、关键字、方法接收器等方面的建议。

您可以在[文档](https://www.jetbrains.com/help/go-lsp/About-go-by-goland.html)中查看完整且持续更新的功能列表。

## 如何开始使用

如果您想试用上述功能，请按以下步骤在 Visual Studio Code 或 Cursor 中开始使用 Go by GoLand LSP：

1. 安装 [Go](https://go.dev/dl/)，并确保 `go` 可执行文件位于系统 `PATH` 中。
2. 如果已经安装，请禁用 Go 团队开发的 [Go 扩展](https://marketplace.visualstudio.com/items?itemName=golang.Go)，因为同一个文件同时运行两个语言服务器会产生重复结果。
3. 在 [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=JetBrains.goland-server) 或 [Cursor](https://open-vsx.org/extension/JetBrains/goland-server) 中打开 *Extensions* 视图，搜索 *Go by GoLand*，然后点击 *Install*。
4. 打开项目中的任意 Go 文件，扩展便会立即导入模块并分析项目。

首次打开 Go 源文件时，最终用户许可协议（EULA）会在单独的编辑器标签页中打开。接受该协议后即可使用扩展。如果您未接受协议就关闭了标签页，下次打开项目时它会再次出现。

## 许可

预览期间，您无需许可证即可免费使用该扩展。每个预览构建版本会在发布 30 天后到期。要续期评估期，您需要安装更新的预览版本。

## 后续计划

不仅开发者能受益于过去只有 GoLand 才提供的代码智能功能，它还能通过降低成本、加快开发速度和提升代码质量，让编码智能体更加高效。因此，我们也在努力让智能体更轻松地使用这款扩展。

我们已经看到这种方法在 [Netflix](https://blog.jetbrains.com/zh-hans/ai/2026/11/how-netflix-made-ai-coding-agents-more-efficient/) 带来了显著改进。基准测试表明，与 JetBrains 代码引擎集成后，智能体能够以更少的 token 和更短的时间完成真实编程任务。敬请关注后续更新！

## 帮助我们决定下一步方向

目前，您可以在 [VS Code](https://marketplace.visualstudio.com/items?itemName=JetBrains.goland-server) 和 [Cursor](https://open-vsx.org/extension/JetBrains/goland-server) 中免费使用公开预览版。欢迎在您的项目中试用。我们期待听到您的反馈：哪些方面表现良好、哪些尚有不足，以及您希望我们接下来加入哪些功能。您可以在 GoLand [Slack 频道](https://jetbrains.enterprise.slack.com/archives/C3FJ8M2PN)中分享想法，也可以使用此[表单](https://intellij-support.jetbrains.com/hc/en-us/requests/new?ticket_form_id=66731&product=goland)提交反馈。

请注意，尽管我们已尽最大努力确保该扩展适合日常开发工作，但它仍是预发布版本，可能包含错误。报告您在实际工作流中遇到的问题，将帮助我们交付稳定的 1.0 版本。

感谢您帮助我们将 GoLand 智能功能带到更多开发环境。

祝编码愉快，  
Sergey Larionov

JetBrains Go Ecosystem 负责人

1 [JetBrains 2026 年开发者生态系统报告](https://devecosystem.jetbrains.com/)

---

本博文英文原作者：[Sergey Larionov](https://blog.jetbrains.com/author/sergey-larionov-jetbrains-com)

本文由 AI 辅助翻译，并经人工审校。如发现任何问题，欢迎在评论区留言指正。
