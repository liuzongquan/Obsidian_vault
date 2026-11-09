---
title: "Mosaic:montage-agnostic self-distilled graph learning for subject-independent ieeg seizure detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09496"
tags: ["MOSAIC", "iEEG", "癫痫检测"]
---

# Mosaic:montage-agnostic self-distilled graph learning for subject-independent ieeg seizure detection

提出MOSAIC跨montage自蒸馏图学习框架，在四个iEEG数据集上提升被试无关癫痫检测。

[阅读原文](https://arxiv.org/abs/2611.09496)

## 内容

arXiv:2611.09496v1 Announce Type: cross
Abstract: Intracranial EEG provides high signal-to-noise ratio and spatial resolution for detecting epileptic activity, but patient-specific electrode placement leads to substantial variation in channel count and montage across subjects. This heterogeneity limits the generalization of existing detectors under subject-independent evaluation. We propose MOSAIC (MOntage-agnostic Self-distilled Adaptive Inter-channel Connectivity learning), a lightweight graph-learning framework for subject-independent iEEG seizure detection. MOSAIC pairs a shared convolutional channel encoder with a patient-agnostic channel-attention module that infers a weighted inter-channel adjacency matrix from the encoded features, requiring no fixed montage graph. An exponential moving average self-distillation objective regularizes each prediction toward a slowly updated per-patient teacher. Across four public iEEG corpora (SWEC-ETHZ long- and short-term, Mayo, FNUSA), MOSAIC outperforms state-of-the-art baselines in F2 and Cohen's $\kappa$ while learning more stable inter-channel adjacencies, demonstrating that self-distilled connectivity learning transfers across unseen implantations.
