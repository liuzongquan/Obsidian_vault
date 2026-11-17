---
title: "VANDERER: Map-Free Exploration using Future-Aware and Visual-Curiosity-Guided Diffusion Policy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.14879"
tags: ["VANDERER", "视觉好奇心", "扩散策略"]
---

# VANDERER: Map-Free Exploration using Future-Aware and Visual-Curiosity-Guided Diffusion Policy

VANDERER用视觉好奇心模块引导预训练扩散策略做无地图探索，效率为前沿搜索2.3倍。

[阅读原文](https://arxiv.org/abs/2606.14879)

## 内容

arXiv:2606.14879v2 Announce Type: replace-cross
Abstract: Mobile agents require efficient exploration strategies to map unseen environments and autonomously plan tasks. Traditional methods rely on generating occupancy maps and optimizing the sequence in which unexplored regions are visited. However, beyond requiring additional sensor suites for reliable pose and depth estimation, occupancy map-based exploration policies often neglect environmental traversability constraints. To address these limitations, we propose VANDERER, an exploration framework that leverages a Visual Curiosity Module (VCM) to guide pre-trained diffusion policies using only monocular image data. This curiosity module predicts the outcomes of proposed actions via a navigation world model and evaluates them through a curiosity cost. The cost then guides the diffusion process toward generating actions that maximize exploration. Evaluated across diverse simulated environments, VANDERER outperforms established baselines, achieving $2.3\times$ the exploration efficiency of Frontier Search. Our results reveal a correlation between visual and geometric curiosity in outdoor environments, demonstrating that VANDERER can effectively leverage this relationship for efficient exploration using simple robotic setups.
