---
title: "From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35702"
tags: ["PlaySmith", "代码世界模型", "游戏Agent"]
---

# From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model

论文提出PlaySmith将VLM游戏知识编译为观察、预测、控制三模块代码，八个2D浏览器游戏上无需评测期VLM调用，单步延迟从4.53秒降至0.29秒。

[阅读原文](https://arxiv.org/abs/2611.35702)

## 内容

arXiv:2611.35702v1 Announce Type: new
Abstract: Vision-language model (VLM) agents can play video games by selecting actions from successive screenshots, but calling a VLM at each decision step incurs prohibitive time and token costs. Compiling a VLM's game knowledge into reusable code would amortize these costs, yet raw visual gameplay entangles autonomous physics with player actions, obscuring the transition dynamics a compiled model needs. To address both challenges, we present PlaySmith, an agent harness that constructs three modules from visual gameplay. First, a visual Observer detects game objects and tracks them across frames with persistent identity. Second, action-conditioned displacement (ACD) links actions to object motion, guiding construction of a stateful Predictor that distinguishes action-driven motion from autonomous physics. Third, a controller uses the Predictor to evaluate candidate action sequences multiple steps ahead and executes the selected action. Across eight 2D browser games, PlaySmith achieves competitive scores relative to direct VLM gameplay using the same backbone, while consuming no VLM tokens during evaluation episodes per game and reducing mean per-step latency from 4.526 to 0.293 seconds. These results demonstrate that a self-constructed code world model can be more practical than direct VLM play in settings requiring repeated deployment.
