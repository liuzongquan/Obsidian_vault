---
title: "CineAct: Interaction-State Agents for Playable, Branching Film Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30613"
tags: ["CineAct", "交互式视频", "Agent"]
---

# CineAct: Interaction-State Agents for Playable, Branching Film Generation

提出状态优先的智能体框架，用语言模型推理并由冻结生成器渲染，显式世界状态建模使多步一致性提升11.4自动分、23.1人工分。

[阅读原文](https://arxiv.org/abs/2611.30613)

## 内容

arXiv:2611.30613v2 Announce Type: replace
Abstract: Open video generators such as MiniMax-H3 produce short clips of only several to a dozen seconds per run. To synthesize longer sequences, existing methods either rely on agentic systems following preset scripts, or roll out autoregressively from the previous clip's last frame, losing off-screen states and accumulating hallucinations across turns. Consequently, users still cannot take an explicit goal, choose how to accomplish it, and see that choice persist across subsequent clips. We study goal-grounded interactive video generation, where one goal admits multiple valid approaches, the user's chosen approach must be executed on screen, and its consequences must persist across clips. To this end, we propose CineAct, a state-first agentic framework in which language-model agents handle reasoning while frozen image and video generators serve purely as renderers. Before interaction, the Architect initializes the world as a spatial layout with cameras, an asset library, and a scene graph; at each turn, the system deduces the planned state change, generates a target end frame with an image generator and rigorously verifies it, and synthesizes intermediate motion with an FL2V model. We further introduce a multi-space benchmark covering two suites: long-horizon step execution and open-intent branching admissibility. Experiments show that explicit world-state modeling boosts multi-step rollout consistency over the pixel-only baseline (+11.4 automated, +23.1 human points) and raises paired branching success toward a shared goal by +30.8 points.
