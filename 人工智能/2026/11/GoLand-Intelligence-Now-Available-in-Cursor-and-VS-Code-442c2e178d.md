---
title: "GoLand Intelligence Now Available in Cursor and VS Code"
source: "The JetBrains Blog"
category: "人工智能"
score: 74
published: "2026-11-25T20:20:14+08:00"
link: "https://blog.jetbrains.com/go/2026/11/25/go-by-goland-public-preview/"
tags: ["GoLand LSP", "Cursor", "VS Code"]
---

# GoLand Intelligence Now Available in Cursor and VS Code

JetBrains发布Go by GoLand LSP公开预览版，将Go语言智能能力带入Cursor等VS Code系编辑器。

[阅读原文](https://blog.jetbrains.com/go/2026/11/25/go-by-goland-public-preview/)

## 内容

What if you could use GoLand’s language intelligence outside the IDE, across multiple development environments? Today, we’re taking the first step toward making this possible by releasing a public preview of the Go by GoLand LSP – an extension for VS Code-based editors, including Cursor. This will bring GoLand intelligence beyond the IntelliJ Platform, making it available to all developers, whatever their workflows look like. In this announcement, we’d like to share what the Go by GoLand LSP is, why we’re releasing it now, and what we have planned for the future.

Go by GoLand is an extension for VS Code-based editors based on language server and debug adapter protocols (LSP and DAP). These open protocols allow code editors and agents to use language-specific features for editing and debugging independently of any particular development environment. This way, developers can benefit from the language intelligence and tools they know from dedicated IDEs, such as GoLand, in general-purpose editors, such as VS Code.

This public preview is a free Beta version that provides some of GoLand’s capabilities (more on that in *[What you can do in this preview](https://blog.jetbrains.com/go/2026/11/25/go-by-goland-public-preview/#what-you-can-do-in-this-preview)*). We’re releasing it to the public to gather your feedback on its performance and hear your feature requests, so that we can continue our work on this project in a way that meets your real needs.

## Code happens in more than one place

As new tools and workflows emerge, development keeps happening in more than one place. In 2026, almost all Gophers (98.2%) use coding agents1, and 82% of them work with agents across two or more surfaces: the IDE, a terminal, or remote cloud environments1.

While we recognize this shift toward agentic development, we believe one thing hasn’t changed and will not change: It’s still the developers who own the resulting code and take responsibility for it. Only 8% of Go developers rarely or never review AI-generated code1. For those who do, strong language support is still essential, and that’s where a deep understanding of Go matters the most.

For years, GoLand has been appreciated for its superior project-wide search, indexing, refactoring, and debugging capabilities, especially in large codebases and monorepos. As these features become increasingly more important for navigating and understanding the code you own, we believe all developers should have access to them – wherever they Go.

That’s why we want to bring GoLand intelligence beyond the IntelliJ Platform. Making it available in VS Code-based editors is the first step on that journey.

## Understanding the whole project

JetBrains, and the Go Ecosystem team in particular, have extensive experience working with customers who have very large codebases or monorepos spanning millions of lines of code. This is the scenario where we know GoLand offers the most value. When developing the Go by GoLand LSP, we focused on what we know best: providing a reliable and reasonably fast experience in projects of all sizes without overconsuming resources.

Our LSP analyzes the project as a whole, not in isolated pieces, so it can provide complete information about the project and its context.

We benchmarked the LSP on a repository with almost 93 million lines of code across 34 modules, more than double the size of the Linux kernel. In our tests, jumping to a definition was virtually instant at 11 ms, which is faster than a single frame on a 60 Hz display. Finding every implementation across all 34 modules took 13 seconds, and the server used 833 MiB of memory throughout, roughly 5% of a 16 GB laptop’s RAM.

We’re continuing to measure and improve our LSP benchmarks.

## What you can do in this preview

As this is the first public preview of the Go by GoLand LSP, its capabilities are currently limited. We’ll be adding more features in later builds. We rely on [your feedback](https://blog.jetbrains.com/go/2026/11/25/go-by-goland-public-preview/#help-us-decide-what-comes-next) to learn which features you would find most helpful, so we can prioritize them.

At the moment, the LSP supports:

* **Code navigation**: Jump to definitions and implementations, find all usages, and explore call and type hierarchies across your entire project.
* **Code analysis**: Catch problems with inspections, including data flow analysis, and apply quick-fixes.
* **Refactoring**: Rename and move symbols safely across the codebase.
* **Running:** Build and run Go packages, save launch configurations for repeat runs.
* **Debugging**: Set breakpoints, step through code, and inspect variables.
* **Testing**: Run and debug tests directly from the editor.
* **Signature help**: get suggestions as you type, see call parameters while you fill in its arguments.
* **Documentation on hover**: Hover over a symbol to read its documentation without leaving your code.
* **Code completion**: Get suggestions for references, import paths, package names, keywords, method receivers, and more.

You can find the full, up-to-date list of features in the [documentation](https://www.jetbrains.com/help/go-lsp/About-go-by-goland.html).

## How to get started

If you’d like to try any of these features, here’s how to start using the Go by GoLand LSP in Visual Studio Code or Cursor:

1. Install [Go](https://go.dev/dl/) and make sure that the go executable is in your system PATH.
2. Disable the [Go extension by the Go team](https://marketplace.visualstudio.com/items?itemName=golang.Go) if you have it, because two language servers on one file give you duplicate results.
3. Open the *Extensions* view in [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=JetBrains.goland-server) or in [Cursor](https://open-vsx.org/extension/JetBrains/goland-server), search for *Go by GoLand*, and click *Install*.
4. Open any Go file in your project, and the extension immediately imports your modules and analyzes the project.

When you open a Go source file for the first time, the End User License Agreement (EULA) opens in a separate editor tab. Accept the agreement to use the extension. If you close the tab without accepting the agreement, it opens again the next time you open a project.

## Licensing

During the preview period, you can use the extension for free without a license. Each preview build expires 30 days after its release. To renew the evaluation period, you have to install a newer preview version.

## What’s next

Not only people can benefit from the code intelligence you could previously find only in GoLand. It can make coding agents more efficient, too, by cutting costs, speeding up development, and improving code quality. That’s why we’re working to make it easier for agents to use this extension as well.

We’ve already seen this approach bring material improvements at [Netflix](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/), where benchmarks showed that an integration with a JetBrains’ code engine helped agents complete real programming tasks using fewer tokens and less time. Stay tuned for more updates!

## Help us decide what comes next

The public preview is now available for free in [VS Code](https://marketplace.visualstudio.com/items?itemName=JetBrains.goland-server) and [Cursor](https://open-vsx.org/extension/JetBrains/goland-server). We encourage you to try it on your project and look forward to hearing your feedback about what works well, what doesn’t, and what we should include next. You can share your thoughts on the GoLand [Slack channel](https://jetbrains.enterprise.slack.com/archives/C3FJ8M2PN) or using this [form](https://intellij-support.jetbrains.com/hc/en-us/requests/new?ticket_form_id=66731&product=goland).

Please remember that while we’ve made every effort to ensure the extension is suitable for regular development work, it is still a pre-release that may contain bugs. Reporting issues you experience in your workflows will help us deliver a stable 1.0 release.

Thank you for helping us bring GoLand intelligence wherever you Go.

Happy coding,  
Sergey Larionov

Head of Go Ecosystem at JetBrains

1 [JetBrains State of Developer Ecosystem Report 2026](https://devecosystem.jetbrains.com/)
