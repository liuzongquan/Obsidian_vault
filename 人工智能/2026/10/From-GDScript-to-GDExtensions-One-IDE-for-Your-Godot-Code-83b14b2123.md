---
title: "From GDScript to GDExtensions: One IDE for Your Godot Code"
source: "The JetBrains Blog"
category: "人工智能"
score: 62
published: "2026-10-29T21:00:44+08:00"
link: "https://blog.jetbrains.com/dotnet/2026/10/29/from-gdscript-to-gdextensions-one-ide-for-your-godot-code/"
tags: ["Rider", "Godot", "GDScript"]
---

# From GDScript to GDExtensions: One IDE for Your Godot Code

JetBrains介绍Rider对Godot的GDScript、C#与C++扩展的一体化支持，2026.3 EAP继续增强调试与场景联动。

[阅读原文](https://blog.jetbrains.com/dotnet/2026/10/29/from-gdscript-to-gdextensions-one-ide-for-your-godot-code/)

## 内容

JetBrains has been [a Platinum sponsor of the Godot Foundation](https://godotengine.org/article/jetbrains-joins-dev-fund-supports-godot/) since August 2025, and we’ve renewed our sponsorship into 2027. Over the past year, Rider has expanded its Godot support to cover GDScript, C#, and C++ GDExtensions in one place. It’s [free for non-commercial use](https://www.jetbrains.com/non-commercial/), including hobby projects, learning, open source, and content creation.

At GodotCon in Amsterdam, the Netherlands, this April, many developers we talked to didn’t know Rider handles GDScript, and many assumed Rider required a paid subscription. If you know Rider mainly as a C# IDE, there’s more in Rider for your Godot project than you might expect.

Along the way, we’ve bundled GDScript support, expanded debugging and testing, introduced an official Godot editor addon, and added project templates for addon developers. The Rider 2026.3 Early Access Program brings another set of improvements you can try today.

Here’s what all that support looks like when you sit down to build your game.

# Work with your scripts and scenes together

A growing Godot project gives you more to keep track of: scripts, signals, resources, and the scene nodes that connect them. Rider helps you follow those connections while you work.

[Rider 2025.2 bundled GDScript support](https://www.jetbrains.com/rider/whatsnew/2025-2/), built on what was previously a community-driven plugin. It brought GDScript-specific code completion, *Find Usages*, *Rename* refactoring, documentation, and inspections into the IDE, alongside the *Scene Preview* tool window, which shows the nodes in your current scene.

That gives you practical ways to explore and change a project: Find where a function is used before editing it, navigate to a declaration, or catch a missing return type while you’re still writing the script.

Rider 2026.2 made working across scenes and code more direct. You can drag nodes from *Scene Preview* into your script to insert their paths, or generate @onready and @export variables. You can select several nodes at once, with paths resolved relative to the script you’re editing. The release also introduced a configurable GDScript formatter and improved resolution of Autoloads and uid:// resource references. [See the 2026.2 updates](https://blog.jetbrains.com/dotnet/2026/07/22/rider-2026-2-release/) for more details.

You can keep building your scenes in Godot while using Rider to navigate, edit, debug, and understand the code behind them.

# Connect Rider to the Godot editor

The official [JetBrains Rider Integration addon](https://store.godotengine.org/asset/jetbrains/jetbrains-rider-integration/) makes setting up that workflow easier.

It detects your Rider installations, lets you choose the version you want to use, and adds a *Use Rider* toggle to Godot’s toolbar. It also applies recommended editor settings, reducing the manual configuration needed to get started.

The addon is available from the Godot Asset Store. Install it in your project, select Rider, and continue working with both editors.

# Debug and test your gameplay

You can debug GDScript in Rider: [Set breakpoints in your scripts](https://www.jetbrains.com/help/rider/Godot.html) and launch the game from Rider, and then execution will stop at your breakpoint. As of Rider 2025.3, you can also [debug specific scenes and tool scripts](https://www.jetbrains.com/rider/whatsnew/2025-3/) and pass arguments to a debugging session.

For C# projects, Rider combines .NET editing and refactoring tools with [Godot-specific navigation and debugging](https://www.jetbrains.com/help/rider/Godot.html).

When a gameplay bug only appears under particular conditions, conditional breakpoints help you stop at the relevant moment. Logging breakpoints let you inspect values without interrupting the game, so you don’t have to scatter print() calls through your scripts. If your project mixes GDScript and C#, you can attach the .NET debugger to a GDScript debugging session and debug GDScript and C# at the same time.

Rider 2025.3 added integration with the [Chickensoft GoDotTest runner](https://www.jetbrains.com/rider/whatsnew/2025-3/), so you can run and debug C# tests from the IDE. It also introduced automatic rebuilding when Rider loses focus, helping changes to exported properties appear in the Godot Inspector without a separate manual build.

Mega Crit moved Slay the Spire 2 from Unity to Godot, and the team uses C# and Rider to develop it.

> “It always feels easy and intuitive to navigate Slay the Spire 2’s codebase using Rider. Setting up multiplayer configurations, running unit tests locally, and getting the rest of the team up to speed has been a breeze as well!”

![](https://blog.jetbrains.com/wp-content/uploads/2026/10/megacrit_logo_transparent.png)

**Casey Yano**
CEO & Co-Founder, Mega Crit

# Build native extensions and reusable addons

Rider’s C++ support covers the native side of a Godot project. Whether you’re writing a GDExtension, contributing to the engine, or maintaining your own engine fork, that code lives in the same IDE as your scripts.

At GodotCon, one developer opened a 5,000-line C++ file that had been slow to work with in their usual editor and found it to be fast in Rider.

CMake support came out of Beta in Rider 2026.2. The same release added Natvis support to the C++ debugger on Linux and macOS, including support for Godot’s godot-cpp.natvis visualizers. Those visualizers make Godot’s native types easier to inspect while debugging.

[Explore the native development updates](https://www.jetbrains.com/rider/whatsnew/2026-2/)

For addon authors, Rider 2026.2 introduced [templates for Godot games, assets, and editor plugins](https://www.jetbrains.com/help/rider/Godot_asset_store_addon.html), with an optional C++ GDExtension managed through CMake. The templates provide project structure, build settings, and run configurations, giving you a starting point for developing and debugging your addon.

When the new Asset Store launched in May, the Godot Foundation [highlighted Rider’s support for addon developers](https://godotengine.org/article/partners_jetbrains_rider_asset_store_addons_support/). Whether you’re sharing a small editor tool or maintaining a native extension, Rider now provides a dedicated workflow for addon development.

# Try the next improvements in the 2026.3 EAP

The [Rider 2026.3 Early Access Program](https://www.jetbrains.com/rider/nextversion/) includes more Godot improvements. These are available in preview builds; they aren’t part of the current stable 2026.2 release. The stable Rider 2026.3 release is due later this year.

For GDScript, the changes make it easier to trace how your scenes and scripts connect:

* **Get completion for unique node names.** Rider suggests %UniqueName references using the nodes marked as unique in your scene.
* **Navigate from code to nodes.** $Node and %UniqueNode references link to the corresponding scene node.
* **Find signal connections.** *Find Usages* now includes connections made through Callable, helping you trace how a callback is connected.
* **Explore expressions while debugging.** Code completion is available in the debugger’s *Immediate* window.
* **Navigate longer scripts.** Code regions appear in the *Structure* view, making it easier to move between sections.

These changes are documented in the [EAP 2 notes](https://youtrack.jetbrains.com/articles/DOTNET-A-403), [EAP 4 notes](https://youtrack.jetbrains.com/articles/DOTNET-A-407), and [*Structure* view issue](https://youtrack.jetbrains.com/issue/RIDER-115251).

A new capability is available for C# debugging. EAP 3 introduced the ability to use the [*Remote Scene* tree and node inspector](https://youtrack.jetbrains.com/issue/RIDER-140036) while debugging C# to see the running game’s live node tree and inspect node properties.

Rider is more reliable when working with several Godot projects at once, too. When Rider launches Godot editors, it can [allocate separate language-server and debugger ports](https://youtrack.jetbrains.com/issue/RIDER-140286), reducing conflicts between instances.

We’re still improving GDScript support, and the conversations at GodotCon helped us understand where it needs more work. Trying the EAP with your own project and telling us what gets in your way helps us make useful improvements.

# Supporting the engine and the people building with it

Beyond the sponsorship, some of our work happens in Godot itself. In October 2025, an [upstream contribution](https://github.com/godotengine/godot/pull/109637) from Rider developer Ivan Šachov extended Godot’s Debug Adapter Protocol support with scene selection and command-line arguments. That’s what lets Rider debug specific scenes and pass arguments to a session. Because the change lives in Godot, other external development tools can build on it too.

Conversations with developers and issue reports also help us identify specific problems to fix.

Feedback from [Photon Engine](https://www.photonengine.com/) helped us identify an issue with how Rider handled GDExtension singletons in GDScript. The resulting [highlighting fix](https://youtrack.jetbrains.com/issue/RIDER-142351) is available in the 2026.3 EAP – a concrete example of a report from a Godot tool developer improving the experience for others. If you build tools or middleware for Godot and something in Rider gets in your way, we want to hear about it.

For a walkthrough of Rider across scripting and native development, watch Matt Ellis’s GodotCon session, [*From Game to Engine: JetBrains Rider as Your One-Stop Godot IDE*](https://www.youtube.com/watch?v=TdaP98BnRyk).

If you already work with an AI agent, Rider can fit into that workflow. [Air](https://www.jetbrains.com/help/rider/Air_in_JetBrains_IDEs.html), our plugin for agentic development, is now in Early Access. It lets you start coding agents from Rider, follow what they’re doing, attach your own skills, and review their changes, while you keep using the debugger and refactorings on the code they produce. Compatible agents you run outside Rider, such as Junie, Claude Code, or Codex, can connect to [Rider’s MCP server](https://www.jetbrains.com/help/rider/mcp-server.html) and use its tools, from the *Rename* refactoring to run configurations.

At JetBrains GameDev Day in September, Sharmishtha Sen showed one version of this in a Godot project. In [*Prompt to Playable World: Live-Building AI-Driven PCG with Godot, C#, and Gemini*](https://www.youtube.com/watch?v=L4gsyW2T6BY), she built a procedural generation pipeline in C# driven by language models, tuned in the Godot Inspector, and debugged in Rider.

# Try it with your project

[Download Rider](https://www.jetbrains.com/rider/download/) and install the [Rider Integration addon](https://store.godotengine.org/asset/jetbrains/jetbrains-rider-integration/) to get started. Rider is free for non-commercial use. To explore the preview features described above, download a [2026.3 EAP](https://www.jetbrains.com/rider/nextversion/) build.

Open a scene, follow a signal connection, or debug the part of your game you’re working on. We’d like to hear what helps, and what still needs work. Share your feedback on [YouTrack](https://youtrack.jetbrains.com/issues/RIDER).

A few of us from the Rider team will be at [GodotFest](https://godotengine.org/article/godotfest-2026/) in Munich, Germany, on November 3–4. If you spot us, say hi and tell us what you’d like Rider to do better.

You can also support the engine directly through the [Godot Development Fund](https://fund.godotengine.org/).
