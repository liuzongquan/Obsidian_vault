---
title: "Shared Geometry As A Rosetta Stone: Cross-Modal Alignment Without Paired Data"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.09411"
tags: ["跨模态对齐", "无配对数据", "几何初始化"]
---

# Shared Geometry As A Rosetta Stone: Cross-Modal Alignment Without Paired Data

提出Wasserstein Procrustes方法，无需配对样本即可对齐独立训练的跨模态表示，并支持无配对的文生图。

[阅读原文](https://arxiv.org/abs/2610.09411)

## 内容

arXiv:2610.09411v2 Announce Type: replace-cross
Abstract: Multimodal representations enable zero-shot classification and retrieval, but aligning independently trained models usually requires large amounts of paired data. Yet, the Platonic Representation Hypothesis suggests that models trained on different modalities may converge spontaneously toward a shared representation geometry. But then, do we even need paired examples for cross-modal alignment? Remarkably, we show that paired examples are unnecessary for coarse cross-modal alignment. Our simple Wasserstein Procrustes method with a coarse geometric initialization aligns two disjoint embedding sets by estimating a single orthogonal map without seeing any pairs. Across datasets, modalities, and unimodal models, we show that we can consistently align independently trained representations without pairs, and standard geometric alignment metrics accurately predict when this is possible. Nevertheless, we can naturally benefit from paired examples. In the very few-pair regime, our method substantially outperforms existing ones, while staying competitive with pair-based methods with more added examples. Finally, we demonstrate that the resulting alignments can enable text-to-image generation without paired examples. These results show that independently trained models often share enough geometry to establish cross-modal correspondence with little or no paired data.
