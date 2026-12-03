---
title: "SURE: Dual-Source Uncertainty-Aware Historical Memory for Aerial Vision-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03878"
tags: ["SURE", "空中视觉语言导航", "不确定性"]
---

# SURE: Dual-Source Uncertainty-Aware Historical Memory for Aerial Vision-Language Navigation

SURE以语义对齐与几何一致性双源不确定性剔除不可靠历史观测，CityNav各评测划分达最优。

[阅读原文](https://arxiv.org/abs/2612.03878)

## 内容

arXiv:2612.03878v1 Announce Type: new
Abstract: Aerial vision-and-language navigation (AVLN) relies on historical observations to maintain scene context over long trajectories. However, relevance to an instruction does not guarantee the reliability of an observation. Ambiguous visual correspondences and uncertain geometric evidence can accumulate in historical memory and repeatedly interfere with subsequent target predictions. This paper presents SURE, a dual-source uncertainty-aware historical memory model that addresses explicit semantic uncertainty and implicit geometric uncertainty. Specifically, we propose Semantic Alignment Uncertainty Estimation (SAUE), which quantifies semantic mismatch and correspondence ambiguity through entropy-regularized optimal transport between RGB regions and instruction features, and Geometric Consistency Uncertainty Estimation (GCUE), which assesses geometric uncertainty using instruction-conditioned depth evidence. Both modules are trained with an auxiliary cross-modal ranking objective. Their estimates are fused into a joint reliability score to reduce the contribution of unreliable observations during historical aggregation. Furthermore, we introduce Reliability-Guided Temporal Goal Update (RGTU) to moderate abrupt target changes under low reliability during inference, without introducing trainable parameters. Experiments on the CityNav benchmark demonstrate state-of-the-art navigation performance across all evaluation splits, supporting the effectiveness of uncertainty-aware historical memory.
