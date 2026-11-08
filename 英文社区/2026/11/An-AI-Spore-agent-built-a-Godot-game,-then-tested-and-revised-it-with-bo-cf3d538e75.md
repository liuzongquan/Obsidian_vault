---
title: "An AI Spore agent built a Godot game, then tested and revised it with bots"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-11-07T21:22:52+08:00"
link: "https://discuss.huggingface.co/t/an-ai-spore-agent-built-a-godot-game-then-tested-and-revised-it-with-bots/191546"
tags: ["Spore", "Godot", "Agent自测"]
---

# An AI Spore agent built a Godot game, then tested and revised it with bots

作者用Spore运行时让AI Agent编写并自测一个Godot小游戏，公开提示、源码与验证脚本。

[阅读原文](https://discuss.huggingface.co/t/an-ai-spore-agent-built-a-godot-game-then-tested-and-revised-it-with-bots/191546)

## 内容

I’m building Spore, an Apache-2.0 runtime for persistent AI agents. Here’s an experiment using it to build and test a small Godot game.

The agent wrote the game, generated its art and sound in code, and wrote bots to test its balance over seeded runs. It passed the first prompt’s targets—but reviewing the results exposed gaps those targets didn’t cover.

A second prompt added requirements. The agent improved its search, revised the bargain mechanic and fixed the ending. Nobody edited the game by hand.

We published the prompts, source, bot results and verification scripts, including a separate check over seeds the agent hadn’t seen. This is one example, not a benchmark or a claim that another run will succeed.

Play:

[play.rhizogrip.com](https://play.rhizogrip.com/keris/index.html)

### [Kêr-Is](https://play.rhizogrip.com/keris/index.html)

Kêr-Is — hold the drowned city of Ys through twelve tides. A procedural Breton legend.

Prompts, source, results and limitations:

Folder
[RHIZOGRIP/spore-demos](https://github.com/RHIZOGRIP/spore-demos/tree/main/godot/keris)

### [spore-demos/godot/keris at main · RHIZOGRIP/spore-demos](https://github.com/RHIZOGRIP/spore-demos/tree/main/godot/keris)

[main/godot/keris](https://github.com/RHIZOGRIP/spore-demos/tree/main/godot/keris)

Spore piloting complex software, with no plugin: a small socket bridge runs inside the app, and the agent writes its own client from one paragraph of protocol. Each demo has a bridge. - RHIZOGRIP/s...

Write-up:

![](https://us1.discourse-cdn.com/hellohellohello/original/3X/4/d/4d5b0944bc97437d917d8fdde277c6e85292c684.webp)
[DEV Community](https://dev.to/clbrge/an-ai-agent-built-a-godot-game-then-is-checking-its-work-3n2d)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/f/a/fabeda5dab0a936a71786647529442494c318d37_2_690x360.webp)

### [An AI agent built a Godot game. Then it checked its work.](https://dev.to/clbrge/an-ai-agent-built-a-godot-game-then-is-checking-its-work-3n2d)

An agent built a game, wrote bots to play it, and adjusted the game from their results. It passed...

I’d be interested in how others evaluate agent-generated tests: what checks do you add when the agent writes both the implementation and its test policies?

3 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/an-ai-spore-agent-built-a-godot-game-then-tested-and-revised-it-with-bots/191546)
