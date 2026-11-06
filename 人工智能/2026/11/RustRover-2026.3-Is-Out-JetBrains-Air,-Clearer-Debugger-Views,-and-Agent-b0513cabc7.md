---
title: "RustRover 2026.3 Is Out: JetBrains Air, Clearer Debugger Views, and Agents That Debug With You"
source: "The JetBrains Blog"
category: "人工智能"
score: 70
published: "2026-11-05T23:53:42+08:00"
link: "https://blog.jetbrains.com/rust/2026/11/05/new-in-rustrover-2026-3/"
tags: ["RustRover", "JetBrains Air", "编码代理"]
---

# RustRover 2026.3 Is Out: JetBrains Air, Clearer Debugger Views, and Agents That Debug With You

RustRover 2026.3 发布，集成 JetBrains Air 支持在 IDE 内运行并审阅 Claude Agent、Codex 等代理改动。

[阅读原文](https://blog.jetbrains.com/rust/2026/11/05/new-in-rustrover-2026-3/)

## 内容

Fixing a bug starts with understanding what your code is doing at runtime: reading the program state, following the call stack, or tracking down a slow function. RustRover 2026.3 makes that work easier to follow, whether you do it yourself or with an AI agent. It also ships with JetBrains [Air](https://www.jetbrains.com/air/ides/), a new layer for running coding agents and reviewing their work in the IDE.

Here’s a quick look at the highlights. For full details, settings, and screenshots, see [What’s New in RustRover 2026.3](https://www.jetbrains.com/rust/whatsnew/).

[Download RustRover 2026.3](https://www.jetbrains.com/rust/download/)

## Run and review your agents’ work in JetBrains Air

JetBrains Air works with the agents you already use, including Claude Agent, Codex, Gemini, GitHub Copilot, Junie, OpenCode, and other ACP-compatible agents. Your existing subscriptions and API keys carry over, with no JetBrains AI subscription required. [Junie Lite](https://junie.jetbrains.com/) gives you a free agent with just a JetBrains Account, and Junie can also work with models running locally through Ollama or LM Studio. When an agent makes changes, you can review them with the surrounding code in view and anchor notes to specific lines in the diff, so the agent knows exactly what to fix.

![RustRover 2026.3 Air ](https://blog.jetbrains.com/wp-content/uploads/2026/11/image-26.png)

## Read debugger views at a glance

Long, fully qualified Rust names can crowd the debugger. RustRover now shortens type names in the *Variables* and *Watches* views and symbol names in the *Frames* view, so the program state and the call stack are easier to scan. Shortening is on by default, and you can turn it off in the settings.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/rustrover-debugger-readability.gif)

## Go from profiler results to the code behind them

When profiler results point you to a hot spot, *Jump to Source* now opens the Rust function behind it instead of reporting *Declaration not found*. Function names in the results are readable instead of mangled. Both improvements work with perf on Linux and DTrace on macOS.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/rustrover-profiler-jump-to-source.jpg)

## Let agents use the debugger

RustRover now provides a debugger MCP server and a `rustrover-debugger` skill that teaches agents how to use it. Instead of stepping through the code yourself, you describe the problem in natural language and let the agent collect the runtime evidence: set breakpoints, step through code, inspect variables, and evaluate expressions. This helps you find issues that are hard to spot from the source code and logs alone, such as a value that’s wrong only at runtime. The agent drives the regular RustRover debugger, so you can follow the session and take over at any point.

To get started, enable the MCP server, then enable and install the `rustrover-debugger` skill for RustRover or your agent of choice. You’ll find the corresponding settings in *Settings | AI*.

![what's new in RustRover 2026.3 mcp debugger](https://blog.jetbrains.com/wp-content/uploads/2026/11/rustrover-debugger-mcp.jpg)

### Work on remote machines without leaving RustRover

You can now work on projects hosted on a remote machine directly from RustRover. Connect to a host over SSH, start a development session, and reconnect to it later, all from the IDE. RustRover now uses native OpenSSH, so it works with the authentication methods your team already relies on, including certificate-based authentication, hardware security tokens such as YubiKey, and ProxyJump.

![](https://blog.jetbrains.com/wp-content/uploads/2026/11/OpenSSH-1.png)

### Help us fix what interrupts your work

RustRover 2026.3 automatically sends error and UI freeze reports to JetBrains, so we can prioritize fixes based on their real impact. Reports contain only technical data, and personal details such as file paths, URLs, and usernames are removed before they leave your machine. You can turn automatic reporting off in the settings. For more details, see the [FAQ](https://youtrack.jetbrains.com/articles/SUPPORT-A-4885/Automatic-Error-Reports-enabled-in-2026.3-release).

### More in this release

RustRover 2026.3 also brings these IntelliJ Platform updates:

* **Sound cues:** RustRover can now play sounds when builds, tests, and other background tasks finish, and screen reader users get audio cues for editor line marks. Learn more from [this blog post](https://jb.gg/jb-ide-sound-cues).
* **Git worktrees:** new worktrees now get a copy of your local project configuration.
* **Plugins page:** installed and [Marketplace](https://plugins.jetbrains.com/) plugins now appear in a single view.
* **Terminal:** the terminal now uses the Ghostty emulator by default for better compatibility with modern CLI tools and terminal-based agents, and you can open terminal tabs in the editor, right next to your code. Learn more from [this blog post](https://blog.jetbrains.com/platform/2026/10/jetbrains-terminal-now-uses-ghostty/).

The full list of changes is on the What’s New page.

### Try RustRover 2026.3

Update to RustRover 2026.3 or download it from our website, and let us know what you think. Share your feedback in the comments below or in our [issue tracker](https://youtrack.jetbrains.com/issues/RUST).

[Get RustRover 2026.3](https://www.jetbrains.com/rust/download/)
