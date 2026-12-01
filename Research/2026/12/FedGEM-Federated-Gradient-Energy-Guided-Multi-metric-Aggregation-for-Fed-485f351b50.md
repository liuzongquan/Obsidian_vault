---
title: "FedGEM: Federated Gradient-Energy Guided Multi-metric Aggregation for Federated Few-Shot Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38641"
tags: ["FedGEM", "联邦少样本", "聚合"]
---

# FedGEM: Federated Gradient-Energy Guided Multi-metric Aggregation for Federated Few-Shot Learning

提出FedGEM用六项语义指标引导联邦少样本学习聚合，在WSI/MRI/CIFAR-10上优于基线。

[阅读原文](https://arxiv.org/abs/2611.38641)

## 内容

arXiv:2611.38641v1 Announce Type: new
Abstract: Federated Few-Shot Learning (FFSL) enables collaborative model training under data scarcity and strict privacy constraints. However, standard FFSL frameworks suffer from client drift, unstable convergence, and suboptimal aggregation under severe data heterogeneity. To address these challenges, we propose FedGEM, a semantic behaviour-guided aggregation framework that identifies reliable, informative client updates prior to global model fusion. FedGEM introduces six complementary semantic indicators: Gradient Energy, Representation Geometry, Prediction Stability, Alignment, Validation Gain, and Diversity. Together, they evaluate learning effectiveness, feature discriminability, prediction consistency, client-global update coherence, generalisation gain, and cross-client complementarity. At the server, these indicators are normalised and fused via a gradient-based adaptive weighting module that dynamically learns each metric's importance during federated optimisation. The resulting semantic quality scores are transformed into confidence-aware aggregation weights via softmax and stabilised with exponential moving average smoothing. Layer-wise trust estimation further refines aggregation by weighting network layers according to their reliability and contribution. Experiments on WSI, MRI brain tumour classification, and CIFAR-10 show that FedGEM outperforms FedAvg, FedProx, FedNova, FCSA, and FedAPA across IID and non-IID settings. FedGEM achieves accuracies of 93.80% (WSI), 96.40% (MRI), and 97.22% (CIFAR-10) under IID distributions, and 91.50%, 95.60%, and 96.55% under non-IID conditions, demonstrating its effectiveness for data-scarce, heterogeneous biomedical analysis.
