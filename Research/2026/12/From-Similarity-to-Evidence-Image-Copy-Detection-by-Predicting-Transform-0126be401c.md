---
title: "From Similarity to Evidence: Image Copy Detection by Predicting Transformation Sequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01604"
tags: ["图像复制检测", "变换序列", "可解释证据"]
---

# From Similarity to Evidence: Image Copy Detection by Predicting Transformation Sequences

将图像复制检测重构为预测变换序列的证据式任务，提出编码器-解码器模型与D4等变的重建指标。

[阅读原文](https://arxiv.org/abs/2612.01604)

## 内容

arXiv:2612.01604v1 Announce Type: cross
Abstract: Image copy detection asks whether a suspect image is a transformed copy of a reference image, a critical question in academic publishing, media verification, and e-commerce. Existing methods rely on pairwise similarity scores, which offer little interpretability and confuse visual similarity with derivability. We reformulate the problem as evidential copy detection: the model predicts the sequence of operations from a fixed vocabulary that derives the suspect image from the reference image. An empty sequence means that no derivation exists. We propose an encoder-decoder model that recovers these sequences. We also introduce the Canonical Jaccard Index, a reconstruction metric that respects the algebraic structure of the dihedral group $D\_4$ and scores non-geometric operations as an unordered set. On DomainNet and a curated multi-domain negative dataset, the models fine-tuned on hard negatives reach a lower false positive rate on content-similar negatives than similarity-based baselines. Their recall is comparable to that of these baselines and exceeds that of a widely used copy-detection descriptor on rotations, vertical flips, and composite sequences. A threshold sweep of that descriptor shows that no single similarity threshold gives both a low false positive rate and high recall. Our models need no threshold tuning. They also recover the applied operations, unlike a zero-shot vision-language model. The predicted sequence serves both as the decision and as a human-readable evidence trail that explains how the suspect image was obtained.
