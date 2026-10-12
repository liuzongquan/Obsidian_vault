---
title: "Fear Is Not Always Fear: Variation in Emotion Label Equivalence Across Datasets"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12841"
tags: ["情感标签", "跨语料迁移", "测量等价"]
---

# Fear Is Not Always Fear: Variation in Emotion Label Equivalence Across Datasets

研究情感标签跨数据集等价性，发现同名fear等标签在GoEmotions、XED和BRIGHTER间不可互换，迁移损失55%判别力。

[阅读原文](https://arxiv.org/abs/2610.12841)

## 内容

arXiv:2610.12841v1 Announce Type: new
Abstract: Emotion classifiers are routinely applied beyond their training data, on the assumption that same-named labels such as fear or surprise mean the same thing across resources. We test this assumption for five labels shared by GoEmotions, XED, and BRIGHTER, comparing models on identical inputs and under cross-corpus transfer. On the same texts, one fear classifier flags 71% as fearful and another 8%, yet the two largely agree on how the texts rank. Across 30 resource-label comparisons, training-label prevalence explains about half of this kind of scale mismatch, and a fitted intercept removes most of it. What recalibration cannot repair is larger: transferred models lose 55% of native discrimination in aggregate, agreement in ranking between classifiers is only weakly related to that loss, and for surprise the resources disagree about which texts express the emotion. The choice of training resource can therefore change conclusions: on two external tweet collections, BRIGHTER- and XED-trained classifiers give opposite answers about which shows more surprise, even after rank normalization, with intervals excluding zero in both directions. A shared emotion label name does not establish an interchangeable measurement target.
