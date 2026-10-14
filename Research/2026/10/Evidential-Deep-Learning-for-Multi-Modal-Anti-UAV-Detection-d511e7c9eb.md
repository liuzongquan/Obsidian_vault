---
title: "Evidential Deep Learning for Multi-Modal Anti-UAV Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01742"
tags: ["证据深度学习", "反无人机", "不确定性融合"]
---

# Evidential Deep Learning for Multi-Modal Anti-UAV Detection

受控消融显示证据学习目标提升反无人机检测精度，但DS融合与时序门控未获支持。

[阅读原文](https://arxiv.org/abs/2609.01742)

## 内容

arXiv:2609.01742v2 Announce Type: replace
Abstract: Anti-UAV systems increasingly fuse multiple sensors, yet their detection heads provide no per-modality reliability signal. This study evaluates whether evidential deep learning (EDL) heads, Dempster-Shafer (DS) evidence fusion, and uncertainty-driven temporal sensor gating improve anti-UAV detection through a controlled ablation on three benchmarks: thermal tracking (AntiUAV600), RGB-audio-RF classification (TRIDENT), and RGB-IR tracking (MM-UAV). The EDL training objective improves accuracy over retrained sigmoid baselines (+5.9 percentage points in accuracy and a tripled tracker-on-absent rate in E1; +4.8 percentage points in classification accuracy in E2, surviving a clip-clustered bootstrap, p = 0.011) and ranks classification errors substantially better (entropy UAUC approximately 0.94 vs. 0.51). The remaining components do not support their respective hypotheses. DS fusion does not outperform simple probability averaging. Dirichlet vacuity adds no ranking power beyond predictive entropy and inverts at the detection level, where extreme background imbalance causes it to encode class membership rather than error likelihood, a failure also observed for entropy and sigmoid confidence. Temporal gating preserves accuracy only when nearly inactive and yields no realised latency saving on shared-backbone hardware. The benefit of evidential learning therefore arises primarily from its training objective rather than its uncertainty estimate; a crop-level control further localises the detection-level breakdown to anchor-level evaluation rather than the learned representation.
