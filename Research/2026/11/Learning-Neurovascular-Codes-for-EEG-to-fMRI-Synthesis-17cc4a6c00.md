---
title: "Learning Neurovascular Codes for EEG-to-fMRI Synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31194"
tags: ["EEG-to-fMRI", "神经血管编码", "跨模态生成"]
---

# Learning Neurovascular Codes for EEG-to-fMRI Synthesis

提出神经血管编码作为共享EEG表示并以随机插值生成fMRI信号，在8个同步EEG-fMRI数据集上平均Pearson相关提升19.1%与19.8%。

[阅读原文](https://arxiv.org/abs/2611.31194)

## 内容

arXiv:2611.31194v2 Announce Type: replace-cross
Abstract: In this paper, we introduce Neurovascular Codes as shared EEG representations for fMRI generation. We first train a separate EEG encoder to predict each fMRI signal, learning target-specific temporal and spectral features from the same EEG window. After training, we freeze the encoders and project their concatenated hidden features into a shared neurovascular code. Conditioned on this code, stochastic interpolant transforms Gaussian noise into a vector of fMRI signals, allowing different responses to be sampled for the same EEG window. We evaluate our approach on eight public simultaneous EEG-fMRI datasets, including four resting-state and four task-based datasets with 61,646 volume-level pairs. Under within-subject and held-out-subject evaluation, our model improves average Pearson correlation over the strongest encoder baselines by 19.1% and 19.8%, respectively. The corresponding improvements over the strongest generator baselines are 18.8% and 47.9%. Beyond reconstruction accuracy, we also evaluate the generated signals using subject-identification classifiers trained on real fMRI. Our method achieves the highest mean accuracy among the evaluated generators. We hope that our work opens up new opportunities for cross-modal brain modeling.
