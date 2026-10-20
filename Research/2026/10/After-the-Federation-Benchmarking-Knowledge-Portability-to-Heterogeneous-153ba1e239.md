---
title: "After the Federation: Benchmarking Knowledge Portability to Heterogeneous Newcomers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26026"
tags: ["FEDNBO", "知识迁移基准", "联邦学习"]
---

# After the Federation: Benchmarking Knowledge Portability to Heterogeneous Newcomers

论文提出FEDNBO七数据集基准评估联邦学习知识向异构新客户端迁移，给出公开响应蒸馏这一强参考基线。

[阅读原文](https://arxiv.org/abs/2610.26026)

## 内容

arXiv:2610.26026v1 Announce Type: new
Abstract: Once historical clients become unavailable, a federation must serve newcomers through the artifact it leaves behind. How much of its knowledge remains useful in an architecture chosen afterward? We introduce FEDNBO, a seven-dataset benchmark that separates knowledge supply, policy identification, and private-model compilation under disjoint data roles. Controlled studies expose inflated oracle gains, architecture-dependent transfer reversals, and a gap between teacher accuracy and private-model utility. Ordinary public-response distillation provides a competitive reference without public task labels or newcomer samples: gains over strengthened local training are 23.52 and 16.62 percentage points on 300 CelebA identities and 300 FedEMNIST writers, respectively. In a complete-pipeline FedEMNIST comparison, this reference reaches 97.13% accuracy with 12.4 seconds of compilation per architecture, versus 97.03% and 67.5 seconds for a HeteroFedTTA reconstruction at the same epoch budget. Equal-count public-input interventions extend support sensitivity to trainable visual backbones. Together, these results establish an auditable benchmark and a strong reference for evaluating the utility, cost and reliability of post-federation knowledge transfer.
