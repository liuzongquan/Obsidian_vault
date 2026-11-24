---
title: "CLIP-FMoE: Scalable CLIP via Fused Mixture-of-Experts with Enforced Specialization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30233"
tags: ["CLIP-FMoE", "混合专家", "零样本"]
---

# CLIP-FMoE: Scalable CLIP via Fused Mixture-of-Experts with Enforced Specialization

提出CLIP-FMoE，用隔离约束对比学习和融合门将MoE引入CLIP微调，提升下游任务并保留零样本能力。

[阅读原文](https://arxiv.org/abs/2611.30233)

## 内容

arXiv:2611.30233v1 Announce Type: new
Abstract: Mixture-of-Experts (MoE) architectures have emerged as a promising approach for scaling deep learning models while maintaining computational efficiency. However, existing MoE adaptations for Contrastive Language-Image Pre-training (CLIP) models suffer from significant computational overhead during sequential training and degradation of zero-shot capabilities. To address these limitations, we propose CLIP-FMoE, a novel approach that integrates MoE architecture into CLIP fine-tuning. Our method uses Isolated Constrained Contrastive Learning, a pipeline that trains specialized experts on cluster-based data partitions to accelerate expert specialization. Additionally, we introduce a Fusion Gate mechanism to mitigate catastrophic forgetting of pre-trained knowledge. Extensive experiments across multiple benchmarks demonstrate that our approach achieves consistent improvements on downstream tasks while preserving zero-shot capabilities. Furthermore, our method demonstrates robust performance across varying context lengths, making it particularly suitable for diverse real-world applications.
