---
title: "FOCUS: A Lightweight Mamba-2 Model for EEG-Based Cognitive Workload Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 65
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32361"
tags: ["FOCUS", "Mamba-2", "EEG 负荷"]
---

# FOCUS: A Lightweight Mamba-2 Model for EEG-Based Cognitive Workload Classification

论文提出约 4 万参数的 Mamba-2 模型 FOCUS，用固定 FFT 分解处理多通道 EEG，在 11 人试点上取得 74.75% 二分类准确率。

[阅读原文](https://arxiv.org/abs/2610.32361)

## 内容

arXiv:2610.32361v1 Announce Type: new
Abstract: Cognitive workload estimation from physiological signals is increasingly relevant in high-risk environments, where continuous and unobtrusive monitoring can inform adaptive systems and safety interventions. This paper presents FOCUS (Frequency-band Optimized Cognitive-load Ultralight SSM), a compact Mamba-2-based model for EEG-based binary workload classification under constrained data conditions. Rather than learning frequency sensitivity from data, FOCUS encodes preprocessed multi-channel EEG using a fixed FFT decomposition that covers the five canonical EEG bands. The proposed model combines depthwise-separable convolution and a weight-shared encoder-bottleneck Mamba-2 pair, with 0.04 million parameters and 0.11 GFLOPs. Evaluated in a pilot study with 11 participants under leave-one-subject-out cross-validation across three cognitively distinct tasks, FOCUS achieves 74.75% accuracy on the full dataset at 0.08 ms GPU model-forward latency. In the weight-sharing ablation, the shared configuration achieves 4.55 percentage points higher accuracy on the full dataset than the non-shared variant while reducing the SSM parameter budget; however, this difference does not reach statistical significance under a two-sided Wilcoxon signed-rank test ($p=0.083$). Overall, the selected FOCUS configuration provides a favorable trade-off between classification performance and computational cost within this controlled pilot setting.
