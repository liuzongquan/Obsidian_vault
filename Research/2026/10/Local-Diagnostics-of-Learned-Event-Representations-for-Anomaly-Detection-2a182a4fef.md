---
title: "Local Diagnostics of Learned Event Representations for Anomaly Detection at the HL-LHC"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13437"
tags: ["异常检测", "HL-LHC", "潜空间诊断"]
---

# Local Diagnostics of Learned Event Representations for Anomaly Detection at the HL-LHC

在COLLIDE-2V的7.5亿事件上评估有监督与自监督神经嵌入用于HL-LHC异常检测，并引入高斯混合模型的局部诊断流程，可无过程标签定位异常并排序判别性观测量。

[阅读原文](https://arxiv.org/abs/2610.13437)

## 内容

arXiv:2610.13437v1 Announce Type: new
Abstract: Anomaly detection, the identification of collision events that deviate from Standard Model expectations, is one of the most promising model-agnostic strategies for new-physics searches at the Large Hadron Collider. Searching for rare events in learned low-dimensional representations removes the need to commit to hand-crafted observables a priori, but sacrifices the immediate physical interpretation those observables provide. For anomaly detection to enter a discovery pipeline, flagged events must therefore be diagnosed locally, both to distinguish potential new physics from mismodeling or detector effects and to identify observables for targeted follow-up searches. We evaluate supervised and self-supervised neural embedding strategies on COLLIDE-2V, a 750-million-event dataset simulated under realistic High-Luminosity LHC conditions, using the reconstruction error of an autoencoder trained in the learned latent space as the anomaly score. Across the configurations and benchmark signals considered, supervised objectives, which exploit simulation process labels during training, generally outperform their self-supervised counterparts and, in their best configurations, improve on an autoencoder trained directly on kinematic features, raising the signal efficiency at 10% background acceptance on all held-out processes. We further introduce a local diagnostic pipeline that fits a Gaussian Mixture Model to the SM latent space, profiles each component through high-level observables without process labels, localizes the flagged events, and ranks observables by their local discriminating power. The ranking recovers the defining kinematics of the held-out processes, while correlating the anomaly score with the same observables quantifies how closely the score tracks them, revealing cases where the most discriminating observable is not the one the score follows most closely.
