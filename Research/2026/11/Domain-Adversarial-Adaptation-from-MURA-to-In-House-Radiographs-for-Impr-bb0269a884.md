---
title: "Domain-Adversarial Adaptation from MURA to In-House Radiographs for Improved Adult Elbow Fracture Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13308"
tags: ["DANN", "肘部骨折", "域适应"]
---

# Domain-Adversarial Adaptation from MURA to In-House Radiographs for Improved Adult Elbow Fracture Classification

用域对抗网络将MURA训练的成人肘部骨折分类迁移到院内小数据集，优于仅源域与简单合并。

[阅读原文](https://arxiv.org/abs/2611.13308)

## 内容

arXiv:2611.13308v1 Announce Type: new
Abstract: We studied domain shift in adult elbow fracture classification from radiographs when training on a large public dataset and deploying on a small, institution-specific dataset (UofL). We implemented a domain-adversarial neural network (DANN) to align feature distributions across source (MURA) and target (UofL) domains while optimizing fracture classification. A pretrained convolutional backbone was adapted to grayscale inputs; the task head predicts fracture presence, and a gradient-reversal-based domain head encourages domain-invariant features via adversarial learning. We compared four settings: (1) Source-only, (2) Target-only (limited labels), (3) Naive merge (pooled training), and (4) DANN (MURA to UofL). Evaluation on UofL test data uses AUC-ROC, and accuracy. DANN outperformed Source-only and Naive merge baselines by reducing domain bias without overfitting to the small target set. Ablations showed that progressive adversarial weight, dataset-size-aware domain loss, and domain-balanced sampling improved stability and target performance. Results demonstrated that domain alignment is a practical path to robust clinical generalization from public to local data.
