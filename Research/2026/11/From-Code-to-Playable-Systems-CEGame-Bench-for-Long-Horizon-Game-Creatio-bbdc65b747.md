---
title: "From Code to Playable Systems: CEGame-Bench for Long-Horizon Game Creation Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.26098"
tags: ["CEGame-Bench", "游戏生成Agent", "长程任务"]
---

# From Code to Playable Systems: CEGame-Bench for Long-Horizon Game Creation Agents

发布跨五个生产引擎的完整游戏创作基准CEGame-Bench，智能体仅16%运行能到达结局，并提出提升评分14.1-24.3分的技能。

[阅读原文](https://arxiv.org/abs/2610.26098)

## 内容

arXiv:2610.26098v2 Announce Type: replace
Abstract: A game ships when a player can launch it, finish it, and return to a saved world, none of which a successful build guarantees, yet game-creation agents are mostly tested on one engine or on one-prompt browser games. We present CEGame-Bench, the first long-horizon benchmark for complete-game creation across five production engines: Defold, Godot, Roblox Studio, Unity, and Unreal Engine. Agents build each game from an empty project and a design document in runs averaging up to 295 steps and 65M tokens; the document doubles as a contract, and a hidden evaluator accepts a game only by real-input play. Under four scaffolds, agents earn most integration points but usually under half the gameplay points, and their games reach the ending in only 16% of runs, while references built by engineers with coding agents score near the maximum, which places this artifact-to-play gap in the agents. No two engines rank configurations alike (Kendall's tau 0.14-0.62), and the same game usually scores higher on Unity and Unreal Engine, which check more before play. We release Game Completion Boost, an agent skill for requirement-driven playtesting and repair that raises the execution-based score of three models by 14.1-24.3 points.
