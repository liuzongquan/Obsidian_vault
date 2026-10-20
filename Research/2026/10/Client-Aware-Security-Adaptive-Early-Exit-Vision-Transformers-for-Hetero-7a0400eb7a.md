---
title: "Client-Aware Security Adaptive Early Exit Vision Transformers for Heterogeneous Federated Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24036"
tags: ["联邦学习", "早退ViT", "异构客户端"]
---

# Client-Aware Security Adaptive Early Exit Vision Transformers for Heterogeneous Federated Learning

提出客户端特定的早退ViT阈值与安全感知路由，在CIFAR-10达88.70%准确率并节省32%深度计算。

[阅读原文](https://arxiv.org/abs/2610.24036)

## 内容

arXiv:2610.24036v1 Announce Type: cross
Abstract: Federated learning (FL) trains a shared model across data-owning clients without centralizing raw data, but client data difficulty and compute budgets can differ. We study local early-exit Vision Transformer (ViT) inference, where an intermediate classifier may return a prediction before the final Transformer stage. The proposed method replaces one global acceptance threshold with a client-specific base threshold from label entropy and shallow-exit confidence, then adjusts each input using predictive entropy, confidence, top-two class margin, and exit depth. Aggregation uses only clients that updated a parameter. Security-aware routing reaches 88.70% CIFAR-10 accuracy with 32.0% depth saving and 73.7% ImageNet-1K top-1 accuracy with 30\% saving. On matched six-client non-IID CIFAR-100, full-depth accuracy is 72.28% versus 68.20--71.80% for four heterogeneous-FL baselines; robustness-aware routing reaches 70.01% with 32.55% saving.
