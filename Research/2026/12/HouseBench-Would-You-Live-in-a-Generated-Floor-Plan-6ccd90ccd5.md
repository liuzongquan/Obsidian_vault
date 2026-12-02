---
title: "HouseBench: Would You Live in a Generated Floor Plan?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01873"
tags: ["HouseBench", "户型生成", "合理性评估"]
---

# HouseBench: Would You Live in a Generated Floor Plan?

发布户型生成基准HouseBench，结合几何拓扑指标与多模态模型缺陷审查，32个模型中仅16%实现入口连通所有房间。

[阅读原文](https://arxiv.org/abs/2612.01873)

## 内容

arXiv:2612.01873v1 Announce Type: cross
Abstract: Floor-plan generators have progressed from GANs to diffusion and language models, yet whether the generated plans are genuinely rational and usable remains unsettled. Two limitations hinder this: conventional metrics rely on ground-truth (GT) similarity and miss fatal rationality defects such as unreachable rooms, while inconsistent inputs and test sets preclude fair comparison. We therefore introduce HouseBench, a benchmark for generative residential floor plans. Its dataset extracts 300 dwellings unit by unit from award-winning projects not publicly available online and unifies their vector annotations into task books with hidden reference plans to prevent contamination. Its evaluation system combines deterministic geometric-topological metrics with defect-level review by a multimodal large language model (MLLM) to score plans across five dimensions: requirement satisfaction, room rationality, functional organization, circulation, and daylight and ventilation. Pairwise human experiments show 87.2% majority agreement, far exceeding GT similarity (67.7%). Aligning leaderboards with mainstream input conditions, we benchmark 32 models. On out-of-distribution tasks, the 26 specialized generators show no clear rationality trend over time, with only 16% connecting the entrance to every room. On high-complexity tasks, their mean score drops from 3.28 to 2.57, whereas general-purpose models are barely affected. Thus, the bottleneck lies not in changing generative architectures, but in shifting from layout-distribution fitting to rationality-oriented spatial-topological reasoning.
