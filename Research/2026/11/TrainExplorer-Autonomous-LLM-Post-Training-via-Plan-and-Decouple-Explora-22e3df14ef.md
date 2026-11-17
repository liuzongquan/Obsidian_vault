---
title: "TrainExplorer: Autonomous LLM Post-Training via Plan-and-Decouple Exploration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20430"
tags: ["TrainExplorer", "自主后训练", "多智能体"]
---

# TrainExplorer: Autonomous LLM Post-Training via Plan-and-Decouple Exploration

提出TrainExplorer，用规划与执行解耦的多智能体框架自主做LLM后训练，PostTrainBench得分39.02。

[阅读原文](https://arxiv.org/abs/2611.20430)

## 内容

arXiv:2611.20430v1 Announce Type: cross
Abstract: LLM-based agents can automate model post-training, accelerating progress toward recursive self-improvement. Despite their promise, existing approaches remain under-explored and face two main challenges: (1) strategy lock-in that limits exploration beyond the initial strategy; and (2) coupled execution that obscures the effects of individual modifications. To address these challanges, we propose TrainExplorer, a multi-agent framework for autonomous post-training, that incorporates strategy planning and execution decoupling, to achieve broaden strategy exploration. First, strategy planning draws on scientific literature to construct a candidate search space of training strategies. Then, decoupled execution enables single-component interventions and attribution to guide strategy exploration. Extensive experiments on PostTrainBench demonstrate that TrainExplorer achieves a weighted aggregate score of 39.02, outperforming Claude Code using the same LLM by 7.32 and surpassing GPT-5.6 Sol-powered Codex, which scores 36.23. Code will be available.
