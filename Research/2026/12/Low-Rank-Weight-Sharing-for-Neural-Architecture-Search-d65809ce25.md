---
title: "Low-Rank Weight Sharing for Neural Architecture Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39067"
tags: ["低秩权重共享", "NAS", "语义分割"]
---

# Low-Rank Weight Sharing for Neural Architecture Search

提出低秩权重共享NAS，让候选卷积学习输入源低秩修正，分类和分割搜索均取得有竞争力结果。

[阅读原文](https://arxiv.org/abs/2611.39067)

## 内容

arXiv:2611.39067v1 Announce Type: new
Abstract: Weight sharing makes neural architecture search less expensive by training candidate architectures within one network, where they reuse the parameters of components they have in common. However, a filter that performs well on features from one incoming edge may be less effective on features from another. We use low-rank weight sharing: candidates share the base weights, and selected convolutions learn a low-rank correction for each input source. We evaluate this design in two architecture search settings that use policy optimization. For image classification, the search policy proposes moves in the continuous representation learned by Neural Architecture Optimization (NAO), using the change in predicted accuracy as its reward. In the classification experiment, the search takes 1.48 A100 GPU-days, and the resulting model has 86.94M non-auxiliary parameters. When the official test split is evaluated after each epoch, accuracy peaks at 98.00% and ends at 97.78%. For semantic segmentation, the policy instead selects a discrete cell and receives a reward measured on labeled images. Under matched 500,000-update training, changing one edge raises best single-scale validation mean intersection over union (mIoU) from 73.942% for our reproduced Auto-DeepLab-S to 74.285%. With multi-scale and flip inference, the corresponding scores are 75.99% and 76.32%, although the selected cell performs worse on its lowest-scoring fifth of images.
