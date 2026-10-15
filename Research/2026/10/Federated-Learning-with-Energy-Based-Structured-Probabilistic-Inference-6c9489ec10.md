---
title: "Federated Learning with Energy-Based Structured Probabilistic Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.30161"
tags: ["FedCRF", "联邦学习", "条件随机场"]
---

# Federated Learning with Energy-Based Structured Probabilistic Inference

提出FedCRF，将联邦学习服务器聚合建模为条件随机场结构化推断，在多个数据集上兼具拜占庭鲁棒与个性化FL能力。

[阅读原文](https://arxiv.org/abs/2606.30161)

## 内容

arXiv:2606.30161v2 Announce Type: replace-cross
Abstract: Federated Learning (FL) enables multiple clients to collaboratively train machine learning models without sharing their local data. However, heterogeneity in client data and the presence of unreliable or adversarial updates make effective server aggregation challenging, motivating methods that adapt client contributions according to their reliability and relationships. In this work, we formulate server aggregation in FL as structured probabilistic inference using conditional random fields. We represent clients as nodes in a graph and define unary and pairwise energy potentials. Unary potentials capture individual client properties, while pairwise potentials encode similarities between clients. This formulation treats individual client evidence and pairwise relationships as coupled evidence in a joint inference problem, allowing client reliabilities to be inferred collectively and the resulting estimates to guide aggregation. Where most FL methods target a single challenge, FedCRF's inferred reliabilities and affinities provide one common representation for global aggregation, Byzantine robustness, clustered FL, and personalized FL. With a single set of hyperparameters, it is competitive with or outperforms specialized methods on CIFAR-10, FEMNIST, and Fed-ISIC2019 across diverse forms of client heterogeneity and unreliability.
