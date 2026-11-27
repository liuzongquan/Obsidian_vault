---
title: "StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34290"
tags: ["StateWeaver", "长视频生成", "状态继承"]
---

# StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation

论文提出StateWeaver，用活动状态与分层协作管理故事状态转换，提升长视频跨镜头一致性。

[阅读原文](https://arxiv.org/abs/2611.34290)

## 内容

arXiv:2611.34290v1 Announce Type: cross
Abstract: Modern video foundation models generate high-quality short clips, but preserving long-video consistency and correctly depicting event-driven state changes remain challenging. Existing agentic workflows face these challenges because continual planning and repair accumulate context, while reference updates remain limited. We introduce StateWeaver, which combines Active States and Hierarchical Collaboration to connect review-driven visual reference updates with cross-shot state inheritance. Active States translate state discrepancies identified during review into concrete visual asset requirements that guide reference construction, validation, and regeneration, preserving identity and already-correct content while repairing target attributes. Confirmed generation results are linked to the corresponding asset states, story time, and reference versions for verification and reuse by subsequent shots. Hierarchical Collaboration isolates execution contexts by task, clip, and repair round, and uses hierarchical memory to organize this process across multiple sets. Across multiple benchmarks, StateWeaver outperforms existing methods and produces long videos with sustained cross-shot consistency under predefined and autonomously planned storyboards.
