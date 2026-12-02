---
title: "UAV-ON 2.0: Towards Realistic Aerial Object-Goal Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01021"
tags: ["UAV-ON 2.0", "无人机导航", "遮挡搜索"]
---

# UAV-ON 2.0: Towards Realistic Aerial Object-Goal Navigation

发布UAV-ON 2.0基准，含4000条语言指令飞行任务，覆盖遮挡、动态目标与执行感知评估。

[阅读原文](https://arxiv.org/abs/2612.01021)

## 内容

arXiv:2612.01021v1 Announce Type: cross
Abstract: Aerial object-goal navigation aims to enable unmanned aerial vehicles (UAVs) to autonomously locate semantically specified targets in large-scale outdoor environments. However, existing aerial ObjectNav benchmarks primarily focus on static targets in relatively open settings, while high-level point-to-point motion interfaces often abstract away the challenges of trajectory planning and flight execution. Consequently, these benchmarks provide limited assessment of active search under occlusion, adaptation to moving targets, and navigation under physical constraints. To address these limitations, we introduce UAV-ON 2.0, a benchmark that advances aerial ObjectNav along three complementary dimensions: occlusion-aware search, dynamic-target search, and execution-aware evaluation. UAV-ON 2.0 comprises 4,000 language-conditioned episodes spanning 20 map families and 35 scene instances, organized into three task settings--open-visible, occluded, and dynamic--with dedicated protocols for scene and object generalization. Beyond expanding the task settings, we establish a modular execution framework that connects high-level navigation decisions to local trajectory planning and flight execution, rather than relying solely on simulator-level point-to-point motion commands. Our evaluation protocol further accounts for time-varying target positions and distinguishes goal-region entry, collision-free goal-region entry, and successful task completion. Baseline evaluations reveal substantially lower success rates for semantic navigation agents in occluded and moving-target settings than in open-visible search, while exposing a pronounced gap between goal-region entry and successful task completion.
