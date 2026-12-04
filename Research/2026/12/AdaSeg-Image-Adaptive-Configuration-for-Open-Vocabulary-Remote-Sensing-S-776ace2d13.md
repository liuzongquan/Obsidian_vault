---
title: "AdaSeg: Image-Adaptive Configuration for Open-Vocabulary Remote Sensing Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37175"
tags: ["AdaSeg", "开放词汇分割", "遥感"]
---

# AdaSeg: Image-Adaptive Configuration for Open-Vocabulary Remote Sensing Semantic Segmentation

AdaSeg用视觉语言策略为每张影像自适应选择算子配置，开放词汇遥感分割平均mIoU提升6.5点。

[阅读原文](https://arxiv.org/abs/2611.37175)

## 内容

arXiv:2611.37175v3 Announce Type: replace
Abstract: Open-vocabulary remote sensing semantic segmentation(OVRSSS) supports diverse Earth observation applications by accommodating flexible semantic vocabularies. Recent approaches introduce inference-time operators (e.g., text expansion and rotation) for semantic recognition and spatial localization. However, their dataset-level gains can conceal regressions on individual images, while nonadditive operator interactions further complicate configuration selection. To address this issue, we initially construct FLAIR-Operator, a dataset that links image evidence and starting configurations to measured operator responses and source-supported sampling distributions. Then, we propose AdaSeg, which uses this dataset to train a vision-language policy for image-adaptive configuration selection through supervised fine-tuning followed by reinforcement learning. Conditioned on image content and prediction feedback, the policy generates an operator configuration that a frozen segmenter executes to produce the final prediction. Experiments on eight remote sensing benchmarks show that AdaSeg achieves an average mIoU of 59.9%, surpassing the previous best OVRSSS method by 6.5 percentage points. Our code and FLAIR-Operator dataset will be released.
