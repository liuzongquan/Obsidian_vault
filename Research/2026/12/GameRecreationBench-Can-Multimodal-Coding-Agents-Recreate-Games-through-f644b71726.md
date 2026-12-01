---
title: "GameRecreationBench: Can Multimodal Coding Agents Recreate Games through Interactive Play?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41733"
tags: ["GameRecreationBench", "多模态Agent", "游戏复现"]
---

# GameRecreationBench: Can Multimodal Coding Agents Recreate Games through Interactive Play?

构建100款游戏的复现基准，要求编码Agent通过试玩重建游戏，七套系统中最高仅得55.12分。

[阅读原文](https://arxiv.org/abs/2611.41733)

## 内容

arXiv:2611.41733v1 Announce Type: new
Abstract: Recreating a game through play requires a coding agent to discover how the game responds to actions and reproduce those behaviors in executable software. Existing game benchmarks mostly evaluate either playing games or building them from written specifications, and recreation through play has so far been studied only on small sets of 2D games. We introduce GameRecreationBench, a benchmark of 100 open-source games, 48 of them in 3D, spanning diverse controls, multiplayer modes, and multi-level progression. Agents play each game through screen frames and keyboard and mouse input and must deliver a standalone Godot recreation, without access to the source code or the evaluation rubric. To score a recreation, we play the same scenarios in it and in the original game, and a video judge compares the two recordings to score mechanics, visual fidelity, game flow, interaction, and runtime stability against a rubric written for each game. Across seven multimodal coding-agent systems, the best scores only 55.12 out of 100, and most lost points come from behavior that never appears in the recreation. This missing behavior lies mainly beyond each game's opening. The best system earns 69.9% of the points in the opening scenario but only 45.7% in scenarios that require further play. Separating playing from building shows that the leading agents rebuild about 90% of the gameplay they reach in play, but their play covers at most a quarter of it. Current agents thus rebuild what a game reveals early, while discovering its later levels, modes, and branches through play remains the central challenge.
