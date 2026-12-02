---
title: "PRiSM: Prototype Regularization for Few-Shot VLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.17820"
tags: ["PRiSM", "少样本", "原型正则"]
---

# PRiSM: Prototype Regularization for Few-Shot VLMs

提出更现实的类别不均衡少样本基准，并给出可插拔的类别原型正则与块式Majorize-Minimize优化器，显著提升现有方法。

[阅读原文](https://arxiv.org/abs/2607.17820)

## 内容

arXiv:2607.17820v3 Announce Type: replace
Abstract: Few-shot adaptation methods have gained significant attention recently in the context of Vision-language Models (VLMs). Yet, current benchmarks rely on strong assumptions about the statistics of the adaptation data, e.g., class balance. We question these simplifying assumptions and introduce a more realistic benchmark that varies both the levels of class balance and the effective number of classes in few-shot tasks via Dirichlet sampling. Surprisingly, under our setting, we observe substantial drops in the performances of state-of-the-art methods, more so when the number of labeled samples increases. To mitigate this, we introduce PRiSM, a class-prototype regularization that can be deployed as a plug and play module on top of any existing baseline method, significantly improving performances. Our method optimizes a novel multi-term loss, which includes a regularizer maximizing inter-class pairwise distances, along with additional terms promoting support-feature alignment and fidelity to the baseline prototypes. Furthermore, we introduce an effective and computationally efficient block Majorize-Minimize optimizer for our objective. More specifically, we derive a valid blockwise Lipschitz constant (i.e., a bound on the Hessian's spectral norm), which can be computed efficiently via the Gershgorin circle theorem. Extensive experiments show that PRiSM improves several baselines, with large gains when dealing with severe class imbalance and high numbers of classes.
