---
title: "U-JEPA: A Predictive Framework for Multimodal Alignment and Pretraining"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41048"
tags: ["U-JEPA", "多模态对齐", "JEPA"]
---

# U-JEPA: A Predictive Framework for Multimodal Alignment and Pretraining

提出U-JEPA联合嵌入预测架构，无对比学习实现多模态对齐，零样本检索相对提升最高16%。

[阅读原文](https://arxiv.org/abs/2611.41048)

## 内容

arXiv:2611.41048v1 Announce Type: new
Abstract: In this work, we investigate whether multimodal alignment can emerge from predictive learning without explicit contrastive optimization. We introduce U-JEPA, a joint-embedding predictive architecture for end-to-end multimodal pretraining that learns aligned representations without contrastive objectives or negative samples. U-JEPA employs an exponential-moving-average (EMA) teacher-student framework with pair-specific prediction targets, encouraging alignment to emerge directly within modality-specific encoders. Crucially, the learned representations remain aligned and directly comparable after the training-specific components are discarded. We evaluate U-JEPA on image-text pretraining using CC3M and CC12M datasets. Compared with CLIP baselines, U-JEPA improves zero-shot image-text retrieval by up to 16% relative, substantially reduces the modality gap, and achieves strong performance across zero-shot classification, vision benchmarks, and compositional understanding, while also supporting token-level late interaction for additional gains. These findings demonstrate that strong cross-modal alignment can emerge from predictive learning without explicit contrastive optimization, suggesting JEPA as a strong alternative to contrastive objectives for multimodal alignment and transferable representations.
