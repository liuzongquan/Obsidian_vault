---
title: "PokeGym: Mastering Long-Horizon, Open-World 3D Games via Graph-Guided Multimodal Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.08340"
tags: ["PokeGym", "GraphEvo", "长程游戏"]
---

# PokeGym: Mastering Long-Horizon, Open-World 3D Games via Graph-Guided Multimodal Evolution

提出PokeGym基准与GraphEvo框架，用图引导多模态测试时演化通关长程3D游戏。

[阅读原文](https://arxiv.org/abs/2604.08340)

## 内容

arXiv:2604.08340v3 Announce Type: replace-cross
Abstract: Mastering long-horizon, vision-only 3D games requires agents to improve from experience across consecutive attempts while coordinating perception, strategy, and action. We introduce PokeGym, a benchmark built upon Pok\'emon Legends: Z-A, comprising 114 navigation, interaction, and target-localization tasks in dense, dynamic urban scenes. PokeGym evaluates test-time improvement across repeated attempts at the same task without exposing game states to the agent. To master PokeGym, we propose GraphEvo, a graph-guided multimodal test-time learning framework that jointly evolves visual enhancements, language strategies, and action macros while keeping the agent backbone frozen. A cross-modal graph predictor estimates the performance of newly generated configurations, and a disagreement-aware selector chooses candidates for execution, enabling efficient search in an open-ended configuration space without exhaustive rollouts. GraphEvo achieves a 60.18% average success rate on PokeGym, outperforming the strongest baseline by over 6%. Ablations demonstrate the contributions of visual adaptation, cross-modal modeling, and graph-guided selection, while experiments on ALFRED show transfer to household tasks.
