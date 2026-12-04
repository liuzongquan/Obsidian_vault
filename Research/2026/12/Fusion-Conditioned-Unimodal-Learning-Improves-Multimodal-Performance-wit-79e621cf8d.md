---
title: "Fusion-Conditioned Unimodal Learning Improves Multimodal Performance with Missing Modalities"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05004"
tags: ["BiCOM", "缺失模态", "双层优化"]
---

# Fusion-Conditioned Unimodal Learning Improves Multimodal Performance with Missing Modalities

提出BiCOM双层条件优化，使单模态编码器保留利于融合的信息，在半数样本缺一模态时平均macro-F1领先基线1.54点。

[阅读原文](https://arxiv.org/abs/2612.05004)

## 内容

arXiv:2612.05004v1 Announce Type: cross
Abstract: Missing modalities are common in real-world multimodal learning applications. Models therefore need features that support prediction from individual modalities while remaining effective when combined with other modalities. A natural solution is to train each modality-specific model independently and then combine their representations. However, we observe that even when each encoder achieves its best single-modality performance with its own classifier, the learned features may still discard information essential for multimodal fusion. To address this issue, we investigate how to learn modality-specific encoders that preserve information useful for fusion while maintaining strong predictive performance when modalities are missing. To this end, we propose Bilevel Conditional Optimization for Multimodal Learning (BiCOM) to connect single-modality learning with multimodal fusion. BiCOM alternates between two steps: (1) freezing the current fusion classifier and training auxiliary encoders to estimate how much each main encoder's single-modality loss could be reduced; and (2) updating the main encoders and fusion classifier using penalties on these gaps together with the full-input loss. This encourages the learned features to support both single-modality prediction and multimodal fusion. Our experiments demonstrate that BiCOM performs well under missing-modality settings. Specifically, when one randomly selected modality is missing in half of the test examples, BiCOM ranks first on three of five benchmarks and achieves the highest average macro-F1 among nine methods, exceeding the best baseline average by 1.54 macro-F1 points. Moreover, with complete inputs, BiCOM is the only method to rank among the top two on all five benchmarks and also achieves the highest average macro-F1, demonstrating that BiCOM matches or outperforms leading methods even when all modalities are available.
