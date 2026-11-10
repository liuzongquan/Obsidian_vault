---
title: "LARGO: Low-Rank Hypernetwork for Handling Missing Modalities"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06086"
tags: ["LARGO", "缺失模态", "低秩超网络"]
---

# LARGO: Low-Rank Hypernetwork for Handling Missing Modalities

提出LARGO低秩超网络，用CP分解将多种缺失模态模型压缩为单网络。

[阅读原文](https://arxiv.org/abs/2605.06086)

## 内容

arXiv:2605.06086v2 Announce Type: replace
Abstract: Addressing missing modalities is an important challenge in multimodal image analysis and often relies on complex architectures that do not transfer easily to different datasets without architectural modifications or hyperparameter tuning. While most existing methods tackle this problem in feature space by engineering representations that are robust to missing inputs, we instead operate in weight space. We propose LARGO, a hypernetwork that compresses the $2^N-1$ dedicated missing-modality models into a single network by modelling the convolutional weights using the Canonical Polyadic (CP) tensor decomposition. Extensive experimental validation on BraTS 2018 (4 modalities, 15 scenarios) and ISLES 2022 (3 modalities, 7 scenarios) shows that our method ranks first in 47 out of 52 configurations, achieving average Dice improvements of +0.68$\%$ and +2.53$\%$ over state-of-the-art baselines (mmFormer, M$^{3}$AE, ShaSpec, SimMLM). A proof-of-concept experiment on avMNIST suggests that LARGO may extend beyond medical imaging to heterogeneous non-medical modalities. Code is available at https://github.com/nielsvyncke/LARGO.
