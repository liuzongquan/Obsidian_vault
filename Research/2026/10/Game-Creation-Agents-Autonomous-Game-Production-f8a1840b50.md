---
title: "Game-Creation-Agents: Autonomous Game Production"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16776"
tags: ["GCA", "游戏自动生产", "Phaser 4"]
---

# Game-Creation-Agents: Autonomous Game Production

提出Game-Creation-Agents，用八个专职智能体把自然语言请求转为可运行的Phaser 4浏览器游戏，人工评测各维度均更优。

[阅读原文](https://arxiv.org/abs/2610.16776)

## 内容

arXiv:2610.16776v1 Announce Type: new
Abstract: Game-Creation-Agents (GCA) turns a natural-language request into a runnable Phaser 4 browser game. The pipeline first builds a multimodal game design document that couples mechanics and scene contracts to grounded visual references. It then projects that document into a runtime scaffold, machine-readable contracts, and deterministic tests. Eight specialized agents next carry out production: scenes are implemented serially, assets are produced in parallel, and one reduced manifest joins the two branches into a single build. Build-linked real-UI checks and a code-blind critic then verify that build and decide whether the game may ship. Each blocker returns to the agent that owns the affected artifact for a bounded repair, and the game is released once all the gates pass. We evaluate finished games separately, through their rendered interfaces alone, over prompt-matched tasks run under a common protocol. GCA achieves stronger requirement satisfaction, core mechanics, content depth, and functional visuals than a comparable open pipeline. In a side-by-side human study, raters also score GCA's games higher on every dimension and prefer them overall.
