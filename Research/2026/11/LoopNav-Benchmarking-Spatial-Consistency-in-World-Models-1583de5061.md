---
title: "LoopNav: Benchmarking Spatial Consistency in World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.22976"
tags: ["LoopNav", "世界模型", "空间一致性"]
---

# LoopNav: Benchmarking Spatial Consistency in World Models

发布LoopNav数据集与基准，含200小时Minecraft环形导航视频，并提出场景图一致性分数评估空间一致性。

[阅读原文](https://arxiv.org/abs/2505.22976)

## 内容

arXiv:2505.22976v4 Announce Type: replace-cross
Abstract: The ability to simulate the world in a spatially consistent manner is a crucial requirement for effective world models. Such a model enables high-quality visual generation, and also ensures the reliability of world models for downstream tasks such as simulation and planning. It must not only retain long-horizon observational information, but also enables the construction of explicit or implicit internal spatial representations. However, existing datasets do not explicitly enforce spatial consistency constraints, limiting both the ability to systematically evaluate this capability and to learn it through data-driven approaches. Furthermore, most existing benchmarks primarily emphasize visual coherence or generation quality, neglecting the requirement of long-range spatial consistency. To bridge this gap, we propose LoopNav, a dataset and corresponding benchmark centered on loop-based navigation for evaluating spatial consistency. The dataset comprises 200 hours of loop-based navigation videos with actions, collected from diverse locations in the open-world environment of Minecraft. We further introduce a Scene Graph Consistency Score(SGCS) to quantify spatial consistency while remaining invariant to pixel-level variations. Dataset, benchmark, and code are open-sourced to support future research.
