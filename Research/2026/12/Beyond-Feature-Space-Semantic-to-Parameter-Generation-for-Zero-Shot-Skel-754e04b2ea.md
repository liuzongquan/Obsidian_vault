---
title: "Beyond Feature Space: Semantic-to-Parameter Generation for Zero-Shot Skeleton-based Action Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01155"
tags: ["ZSSAR", "零样本动作识别", "参数生成"]
---

# Beyond Feature Space: Semantic-to-Parameter Generation for Zero-Shot Skeleton-based Action Recognition

将零样本骨架动作识别从特征空间迁移到参数空间，用扩散模型生成未见类参数并用自编码器压缩，缓解跨域与跨模态偏差。

[阅读原文](https://arxiv.org/abs/2612.01155)

## 内容

arXiv:2612.01155v1 Announce Type: new
Abstract: Zero-Shot Skeleton-based Action Recognition (ZSSAR) aims to transfer knowledge from seen to unseen classes by aligning skeleton and text features in a shared embedding space. Existing approaches are trained on data from seen classes and assume unbiased generalization to unseen classes with feature alignment. However, the shared embedding space is learned under seen-class supervision and is inevitably affected by both seen-class distributions and cross-modal representation discrepancies. As a result, its generalization to unseen classes suffers from two types of bias: (1) inter-domain geometric bias and (2) intra-domain cross-modal bias, both of which hinder effective zero-shot recognition. To this end, we propose to shift zero-shot transfer from the feature space to the parameter space. Our key insight is that recognition decisions are ultimately shaped by model parameters, and directly synthesizing parameters for unseen classes across inter- and intra-domains helps reduce embedding bias. Based on this insight, we propose an adaptive Semantic-to-Parameter Generation framework. Specifically, to alleviate bias in the inter-domain space, this framework employs a prior-guided parameter-generation module to generate unseen class parameters using a diffusion model. To further handle the high computational complexity of generating parameters, an AE based parameter compression strategy is designed. Additionally, to reduce intra-domain cross-modal bias, we incorporate a matrix-factorized transfer module based on skeleton-text mapping invariance, facilitating robust knowledge transfer from text to skeleton modalities. Extensive experiments validate the effectiveness of our approach, consistently outperforming existing state-of-the-art methods.
