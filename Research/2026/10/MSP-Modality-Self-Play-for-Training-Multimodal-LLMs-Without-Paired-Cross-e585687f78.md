---
title: "MSP: Modality Self-Play for Training Multimodal LLMs Without Paired Cross-Modal Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20965"
tags: ["MSP", "多模态自博弈", "无配对数据"]
---

# MSP: Modality Self-Play for Training Multimodal LLMs Without Paired Cross-Modal Data

提出模态自博弈MSP，用代理文本描述替代配对跨模态数据，实现零样本模态组合并在多基准达最优或接近最优。

[阅读原文](https://arxiv.org/abs/2610.20965)

## 内容

arXiv:2610.20965v1 Announce Type: new
Abstract: Large multimodal models have achieved remarkable progress by scaling model capacity and training on massive paired multimodal data. However, this paradigm introduces a fundamental bottleneck: aligned multimodal datasets are expensive to curate, difficult to scale across diverse modality combinations, and increasingly constrain further progress. We introduce Modality Self-Play (MSP), a training framework for multimodal foundation models based on proxy-mediated modality composition. Instead of relying on paired cross-modal data, MSP uses anchor-supporting proxy textual descriptions of unseen modalities as semantic bridges during training. Given an observed modality (e.g., image or audio), the model generates proxy descriptions for complementary unseen modalities, which are then encoded and aligned with the observed modality through learned bridges, enabling cross-modal interaction without real paired non-text supervision.
Our central hypothesis is that proxy text, combined with contrastively trained pretrained encoders, provides sufficient semantic structure for multimodal composition to emerge. We show that MSP enables zero-shot modality composition: models trained only with a real anchor modality and accompanying proxy descriptions can integrate and reason over multiple modalities at inference time despite never observing real paired non-text data during training. Empirically, MSP achieves state-of-the-art or competitive performance on multiple multimodal benchmarks. Ablation studies further demonstrate that learned bridges improve alignment, while anchor-supporting proxy descriptions enable effective cross-modal composition. MSP removes the need for real paired non-text (e.g., audio-vision) supervision, while continuing to rely on modality-text pairs, pretrained contrastive encoders, and modality-distribution bridge calibration.
