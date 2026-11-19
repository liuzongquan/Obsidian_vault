---
title: "FusionCLIP: Multimodal Contrastive Pretraining for Fusion Plasma Diagnostics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09493"
tags: ["FusionCLIP", "托卡马克", "对比预训练"]
---

# FusionCLIP: Multimodal Contrastive Pretraining for Fusion Plasma Diagnostics

FusionCLIP用对比学习对齐托卡马克可见光视频与异步诊断信号，构建1307炮数据集，联合得分89.07%。

[阅读原文](https://arxiv.org/abs/2611.09493)

## 内容

arXiv:2611.09493v2 Announce Type: replace-cross
Abstract: Visible-light videos and multivariate diagnostic signals provide complementary observations of tokamak discharges. However, existing fusion pretraining methods primarily learn representations by reconstructing or predicting observations, leaving the correspondence between these modalities underexplored. Representation learning is further challenged by spatially localized plasma regions in video frames and substantial differences in diagnostic sampling rates. We propose FusionCLIP, a multimodal contrastive pretraining framework. A selective video encoder retains informative visual tokens, while a query-based time-series encoder integrates asynchronous diagnostic signals using their observation timestamps. Contrastive learning aligns representations of the two modalities. We construct the EAST Multimodal Diagnostics (EAST-MMD) dataset, comprising 1307 EAST discharges, and evaluate the model through independent fine-tuning on three tasks: disruption prediction, edge-localized mode (ELM) classification, and H98 regression. FusionCLIP achieves a Joint score of 89.07%, with absolute gains of 2.41% and 2.90% over the best competing baseline, and the in-domain contrastive pretraining baseline CLIP-Base, respectively. Ablations and attention visualizations further support the contributions of its key components.
