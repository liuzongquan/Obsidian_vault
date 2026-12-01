---
title: "StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40451"
tags: ["StateStream", "世界状态推理", "长视频生成"]
---

# StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation

提出StateStream，用持久世界状态程序与状态引导记忆控制冻结视频生成器，提升交互长视频状态保持。

[阅读原文](https://arxiv.org/abs/2611.40451)

## 内容

arXiv:2611.40451v1 Announce Type: new
Abstract: Generating interactive long videos requires tracking an evolving world and reasoning about the consequences of user interactions, two essential capabilities for world modeling. Recent work emphasizes visual consistency over extended durations, yet state-aware interactivity also requires interpreting interactive prompts in context and retaining their effects through the subsequent generation process. To address this challenge, we present an agentic framework for world-state reasoning and planning on a frozen video generator without task-specific training. The framework links prompt interpretation and visual evidence through a shared world-state representation. Specifically, World-State Planning uses a persistent state program to resolve memory-dependent prompts and construct execution plans with action dependencies. State-Guided Memory Control coordinates persistent text conditioning with state-guided access to and local revision of entity-indexed visual references. Feedback-Guided Execution checks generated frames to govern step progression and memory updates, distinguishing requested changes from accepted visual evidence. We also introduce an evaluation protocol using timed interactive prompts and visual outcome checks to assess execution and long-horizon state retention, with causal and conditional tasks alongside paired interaction evaluation. Experiments show improved interaction success and long-horizon state retention, with gains on causal and conditional tasks and comparable visual quality, marking a step toward state-aware world modeling.
