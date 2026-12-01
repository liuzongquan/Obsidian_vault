---
title: "IDSelect: A RL-Based Cost-Aware Selection Agent for Video-based Multi-Modal Person Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.18990"
tags: ["IDSelect", "强化学习", "多模态识别"]
---

# IDSelect: A RL-Based Cost-Aware Selection Agent for Video-based Multi-Modal Person Recognition

提出强化学习成本感知选择器IDSelect，为每段视频按模态选择模型，在CCVID上减少92.4%计算并提升1.8%准确率。

[阅读原文](https://arxiv.org/abs/2602.18990)

## 内容

arXiv:2602.18990v3 Announce Type: replace
Abstract: Video-based person recognition achieves robust identification by integrating face, body, and gait. However, current systems waste computational resources by processing all modalities with fixed heavyweight ensembles regardless of input complexity. To address these limitations, we propose IDSelect, a reinforcement learning-based cost-aware selector that chooses one pre-trained model per modality per-sequence to optimize the accuracy-efficiency trade-off. Our key insight is that input-conditioned selection discovers complementary model choices that surpass fixed ensembles with fewer resources. IDSelect trains a lightweight agent end-to-end using actor-critic reinforcement learning with budget-aware optimization. The reward balances recognition accuracy with computational cost, while entropy regularization prevents premature convergence. At inference, the policy selects the most probable model per modality and fuses modality-specific similarities for the final score. Extensive experiments on challenging video-based datasets demonstrate IDSelect's superior efficiency: on CCVID, it achieves 95.9% Rank-1 accuracy with 92.4% less computation than strong baselines while improving accuracy by 1.8%; on MEVID, it reduces computation by 41.3% while maintaining comparable Rank-1 accuracy.
