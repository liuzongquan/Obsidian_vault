---
title: "SiliconGym: A Versatile Reinforcement Learning Environment for Agentic EDA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25658"
tags: ["SiliconGym", "EDA", "强化学习"]
---

# SiliconGym: A Versatile Reinforcement Learning Environment for Agentic EDA

提出SiliconGym跨任务跨工具链EDA强化学习环境，RL批次提速21.9%。

[阅读原文](https://arxiv.org/abs/2611.25658)

## 内容

arXiv:2611.25658v1 Announce Type: new
Abstract: Reinforcement learning (RL) with electronic design automation (EDA) feedback is advancing large language models for hardware design and verification. Extending these gains to hardware-engineering agents requires environments that span tasks, preserve state across tool calls, and support large hierarchies alongside parallel rollouts. We present SiliconGym, the first versatile, cross-task and cross-toolchain RL environment for hardware design and verification. By decoupling versioned workspaces, budgeted execution, and acceptance-gated scoring, SiliconGym scales from module-level RTL, testbench, and PPA tasks to multi-round repository repair and full-hierarchy SoC flows. Streaming dispatch overlaps tool checks with generation, finishing a 256-answer RL batch 21.9% faster than native ChipSeek. Using interchangeable open-source and commercial backends, we show that open-source-trained functional correctness transfers cleanly to commercial simulation, while paired netlist evaluation reveals when open-source PPA gains survive commercial synthesis.
