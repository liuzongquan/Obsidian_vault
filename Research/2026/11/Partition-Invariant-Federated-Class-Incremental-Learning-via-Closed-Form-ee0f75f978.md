---
title: "Partition-Invariant Federated Class-Incremental Learning via Closed-Form Aggregation of Sufficient Statistics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36249"
tags: ["FedIAL", "联邦增量学习", "闭式聚合"]
---

# Partition-Invariant Federated Class-Incremental Learning via Closed-Form Aggregation of Sufficient Statistics

提出FedIAL，固定预训练特征下用充分统计量闭式聚合替代迭代联邦优化，CIFAR-100精度提升5.6点。

[阅读原文](https://arxiv.org/abs/2611.36249)

## 内容

arXiv:2611.36249v1 Announce Type: cross
Abstract: Federated Class-Incremental Learning (FedCIL) requires a model to recognize an expanding set of visual categories while its training data remain distributed across clients that cannot share them. Most existing methods treat this as an iterative optimization problem, repeatedly fine-tuning the network and averaging updates whenever new classes appear, which is costly and makes the global model sensitive to the client data distribution. Strong pretrained visual representations raise a more basic question: if such a representation is kept fixed, does learning the classifier still require iterative federated optimization? We show that it does not. With fixed features, classifier learning becomes a closed-form statistical estimation problem: clients share compact summaries of their data instead of gradients, and the server combines them into the same classifier that centralized training on that data would produce. A separate difficulty is specific to the incremental setting: classifiers of newly introduced classes receive no evidence from previously learned ones. We address it with a replay of stored feature embeddings coordinated across clients, without storing or transmitting raw images. We instantiate both ideas in FedIAL, a Federated and Incremental Analytic class Learning algorithm. On CIFAR-100 and TinyImageNet, FedIAL improves final accuracy by 5.6 and 13.8 points over the strongest baseline, with a single synchronization cycle per task and over 90% less energy than generative-replay methods. On the domain-shifted ImageNet-R, a single, bounded adaptation of the representation before incremental learning recovers nearly all the accuracy of continuous adaptation (72.00 vs. 72.20) at a quarter of the energy.
