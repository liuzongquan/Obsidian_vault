---
title: "EEG-FM-Audit: A Systematic Evaluation and Analysis Pipeline for EEG Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26910"
tags: ["EEG-FM-Audit", "脑电基础模型", "评测流程"]
---

# EEG-FM-Audit: A Systematic Evaluation and Analysis Pipeline for EEG Foundation Models

提出EEG-FM-Audit评测流程，含公平调参、范式消融与神经生理探测，发现调优监督基线可媲美EEG基础模型。

[阅读原文](https://arxiv.org/abs/2605.26910)

## 内容

arXiv:2605.26910v2 Announce Type: replace-cross
Abstract: EEG foundation models (EEG-FMs) show potential for learning generalized representations from heterogeneous EEG signals. However, existing studies exhibit three critical limitations: opaque model tuning, unverified contributions of complex learning paradigms to EEG-FMs, and a limited understanding of the neurophysiological features that FMs rely on to make decisions. To address these challenges, we propose EEG-FM-Audit, a systematic evaluation and diagnostic pipeline comprising three modules: (1) a fairness-calibrated benchmarking protocol ensuring fair comparisons through model-tailored hyperparameter optimization for EEG-FMs and supervised baselines; (2) three paradigm-level ablation workflows isolating contributions of heterogeneous data scale, self-supervised pretraining, and pretrained linguistic priors; and (3) a neurophysiological probing (NPP) framework exploring whether FMs leverage valid EEG features. Extensive experiments across four leading EEG-FMs and five supervised models on four datasets reveal that well-tuned supervised baselines can match or outperform tuned FMs in some cases, despite requiring significantly fewer parameters. Furthermore, ablation analysis indicates that FM pre-training is indispensable for data-scarce downstream tasks, whereas the contribution of pre-trained linguistic components depends heavily on model architecture. Finally, NPP analysis shows that FMs generally extract the established temporal, spatial, and spectral characteristics of the evaluated datasets, establishing a systematic diagnostic benchmark for assessing EEG-FMs.
