---
title: "SpikeEEGNet: Spike-Driven Masked Autoencoder for Efficient EEG Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39745"
tags: ["SpikeEEGNet", "脉冲神经网络", "EEG"]
---

# SpikeEEGNet: Spike-Driven Masked Autoencoder for Efficient EEG Modeling

脉冲驱动掩码自编码器在五个EEG数据集追平或超越ANN，推理延迟仅19.9微秒。

[阅读原文](https://arxiv.org/abs/2611.39745)

## 内容

arXiv:2611.39745v1 Announce Type: cross
Abstract: Electroencephalography (EEG) reflects the dynamics of underlying neuronal activity. However, most EEG decoding methods rely on artificial neural networks (ANNs), which use dense, continuous-valued computations that differ fundamentally from the discrete, spike-driven (0/1) communication of biological neural systems. Spiking neural networks (SNNs) provide a biologically inspired alternative by modeling spike timing explicitly, offering fine-grained spatiotemporal processing and potential advantages for transient EEG event prediction and brain-state classification. Nevertheless, their sparse spike representations can constrain feature expressiveness. To address this challenge, we propose SpikeEEGNet, a highly efficient SNN framework coupled with a self-supervised spike-driven masked autoencoder (SMAE) pretraining paradigm. By reconstructing randomly tube-masked EEG signals, the model learns robust spatiotemporal representations from unlabeled data and supports efficient downstream fine-tuning and personalized clinical adaptation. Experiments on five datasets, including three motor-imagery benchmarks and two early seizure-prediction cohorts--one of which is a private clinical cohort comprising 20 subjects--show that SpikeEEGNet consistently matches or surpasses state-of-the-art (SOTA) ANN-based methods. It achieves an ultra-low inference latency of $19.9\,\mu\text{s}$, less than 10\% of that of recent Transformer-based ANNs, while attaining SOTA accuracy of 76.8\% on the large-scale OpenBMI dataset. In the challenging early seizure prediction task on our private clinical cohort, SpikeEEGNet achieves the highest AUROC of 0.734 and improves sensitivity to 67.8\%, demonstrating its potential for efficient clinical EEG monitoring.
