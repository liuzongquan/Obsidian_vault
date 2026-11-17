---
title: "PEIRA: Learning Predictive Encoders through Inter-View Regressor Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17671"
tags: ["PEIRA", "自监督学习", "JEPA"]
---

# PEIRA: Learning Predictive Encoders through Inter-View Regressor Alignment

分析JEPA变体稳定性并提出PEIRA，仅有非平凡全局最优解，ImageNet-1K上与VICReg竞争。

[阅读原文](https://arxiv.org/abs/2605.17671)

## 内容

arXiv:2605.17671v2 Announce Type: replace-cross
Abstract: Non-contrastive self-supervised learning (SSL) is an effective framework for predictive representation learning, but popular (and in practice effective) methods such as SimSiam, BYOL, I-JEPA or DINO, which rely on a form of self-distillation to train a teacher-student network, remain poorly understood as they typically do not minimize a well-defined objective. We analyze the dynamics of a variant of the Joint Embedding Predictive Architecture (JEPA) using a regularized linear regressor to predict the learned representations of two views of the data from one another, and fully characterize its stability: non-collapsed stable equilibria align with leading nonlinear canonical correlation subspaces, while collapsed equilibria may also be stable attractors. Motivated by this result, we introduce PEIRA, a non-contrastive SSL method with an explicit objective defined through the trace of the optimal linear regressor. We show that its only stable equilibria are nontrivial global minimizers and recover the same canonical correlation subspaces, with regularization selecting the effective dimension. Experiments on ImageNet-1K and CIFAR-10 show PEIRA is competitive with VICReg and LeJEPA baselines, and qualitative empirical results support the theory. Project page: https://peira-ssl.github.io. Code: https://github.com/MichaelArbel/peira-loss (loss implementation), https://github.com/Basile-Terv/PEIRA (experiment reproduction).
