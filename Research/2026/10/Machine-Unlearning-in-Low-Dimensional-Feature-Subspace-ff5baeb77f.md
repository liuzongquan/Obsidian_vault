---
title: "Machine Unlearning in Low-Dimensional Feature Subspace"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.22456"
tags: ["LOFT", "机器遗忘", "低维子空间"]
---

# Machine Unlearning in Low-Dimensional Feature Subspace

提出LOFT，在低维特征子空间用小型投影矩阵实现高效机器遗忘，无需重复访问原始数据。

[阅读原文](https://arxiv.org/abs/2601.22456)

## 内容

arXiv:2601.22456v3 Announce Type: replace-cross
Abstract: Machine Unlearning (MU) aims at removing the influence of specific data from a pretrained model while preserving performance on the remaining data. In this work, a novel perspective for MU is presented upon low-dimensional feature subspaces, which gives rise to the potentials of separating the remaining and forgetting data herein. This separability motivates our LOFT, a method that proceeds unlearning in a LOw-dimensional FeaTure subspace from the pretrained model through principal projections, which are optimized to maximally capture the information of the remaining data and meanwhile diminish that of the forgetting data. During unlearning, LOFT simply optimizes a small-size projection matrix that can be flexibly inserted into the pretrained model, requiring just one-shot feature fetching from the pretrained model. LOFT demonstrates that effective and efficient MU can be achieved in low-dimensional feature subspaces even without repeated raw-data access or updates to the entire pretrained model. Extensive experiments validate the significantly lower computational overhead and superior unlearning performance of LOFT across diverse models, datasets, tasks, and applications. Code is publicly available.
