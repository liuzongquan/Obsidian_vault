---
title: "VersusQ: Pairwise Margin Reasoning for Generalizable Video Quality Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.21130"
tags: ["VersusQ", "视频质量评估", "成对比较"]
---

# VersusQ: Pairwise Margin Reasoning for Generalizable Video Quality Assessment

提出成对比较式视频质量评估VersusQ与Margin-Coupled GRPO，提升跨域泛化与细粒度排序。

[阅读原文](https://arxiv.org/abs/2605.21130)

## 内容

arXiv:2605.21130v2 Announce Type: replace
Abstract: Large Multimodal Models (LMMs) have shown promise for video quality assessment, but most methods still predict an absolute score for each video. Such pointwise supervision often mixes perceptual quality with dataset-specific calibration, including annotation protocols, rating habits, and score distributions. As a result, the learned scoring rule may work well within a benchmark but transfer poorly across unseen domains. We argue that relative comparisons alleviate the absolute-scale calibration bias by focusing purely on perceptual differences rather than dataset-specific rating habits. Consequently, we propose VersusQ, a pairwise margin reasoning framework driven entirely by direct comparisons. Specifically, VersusQ performs LMM-based comparison between two videos, reasons about their visual and temporal quality differences, and predicts a signed continuous margin that captures both the preferred choice and the degree of difference. Furthermore, to align interpretable comparison rationales with fine-grained numerical differences, we introduce Margin-Coupled GRPO, which jointly optimizes rollout-based relational reasoning and continuous margin regression. Extensive experiments on multiple public VQA benchmarks demonstrate that VersusQ achieves state-of-the-art performance, strong cross-domain generalization, and reliable fine-grained ranking under heterogeneous evaluation scenarios.
