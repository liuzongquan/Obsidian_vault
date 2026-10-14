---
title: "On the Sparsity-Storage-Accuracy Tradeoff in Parsimoniously Activated Dictionary Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.22352"
tags: ["字典学习", "稀疏表示", "VL模型加速"]
---

# On the Sparsity-Storage-Accuracy Tradeoff in Parsimoniously Activated Dictionary Learning

为稀疏激活字典学习给出MAP生成式解释，推导稀疏-存储-精度权衡并用于加速视觉语言模型推理。

[阅读原文](https://arxiv.org/abs/2606.22352)

## 内容

arXiv:2606.22352v2 Announce Type: replace-cross
Abstract: Dictionary learning has long been studied from both optimization and probabilistic perspectives. While formulations with element-wise sparsity regularization (e.g., L1-based sparse coding) admit well-established probabilistic interpretations, many structured variants that impose global constraints lack a clear and tractable generative view. In this paper, we revisit a class of practically effective yet theoretically under-explored dictionary learning methods that impose a simple global regularization on the number of activated dictionary atoms, which we term parsimoniously activated dictionary learning (PADL). We show that PADL admits an equivalent formulation as maximum a posteriori estimation under a structured generative model, with auxiliary latent variables that govern global activation patterns. This formulation allows us to derive generalization guarantees that are difficult to obtain under the original formulation. More importantly, it yields an analytical characterization of the tradeoff between sparsity, storage cost, and reconstruction accuracy, enabling data-driven estimation of optimal hyperparameters. Based on this connection, we develop an efficient and interpretable PADL algorithm that eliminates manual hyperparameter tuning, achieving improved reconstruction performance under comparable sparsity levels on visual benchmarks. We further demonstrate its practical utility in accelerating inference for vision-language models.
