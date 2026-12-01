---
title: "Do single-cell foundation models need 512 dimensions for one number?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40040"
tags: ["单细胞基础模型", "值嵌入", "scGPT"]
---

# Do single-cell foundation models need 512 dimensions for one number?

发现四维值嵌入即可保留单细胞基础模型掩码预测增益，双特征编码器可迁移至scGPT。

[阅读原文](https://arxiv.org/abs/2611.40040)

## 内容

arXiv:2611.40040v1 Announce Type: cross
Abstract: Single-cell foundation models represent counts through high-dimensional value embeddings or ranked feature tokens. We asked how many dimensions counts need and what the network computes. In a controlled Transformer, a four-dimensional value track separated from a wide gene-identity backbone retains nearly all masked-prediction net gain, and an affine value encoder replaces pretrained value curves with little transfer loss. Across cohorts, clamping detected-gene values retains most gain in annotation, surface-protein prediction and perturbation-shift consistency, consistent with prevalent single-molecule counts. A two-feature encoder combining tie-free rank and within-cell standardised magnitude improves controlled retraining and preserves annotation when grafted onto pretrained scGPT. Gene offsets and three linear cell-level scalars approximate masked prediction and predict responses to count thinning. Depth leads in the controlled model; cell type leads in scGPT. Matched controls show that attribution, attention, dictionary and probe readouts can reflect depth, gene frequency, hub degree or directions that transfer little output.
