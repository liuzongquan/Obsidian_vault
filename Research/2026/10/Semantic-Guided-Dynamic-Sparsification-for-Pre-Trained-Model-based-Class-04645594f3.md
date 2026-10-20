---
title: "Semantic-Guided Dynamic Sparsification for Pre-Trained Model-based Class-Incremental Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.21345"
tags: ["SGDS", "类增量学习", "稀疏子空间"]
---

# Semantic-Guided Dynamic Sparsification for Pre-Trained Model-based Class-Incremental Learning

SGDS通过语义引导动态稀疏化塑造类特定激活子空间，在冻结预训练模型的类增量学习中取得SOTA。

[阅读原文](https://arxiv.org/abs/2601.21345)

## 内容

arXiv:2601.21345v3 Announce Type: replace
Abstract: Class-Incremental Learning (CIL) requires a model to continually learn new classes without forgetting old ones. A common and efficient solution freezes a pre-trained model and employs lightweight adapters, whose parameters are often forced to be orthogonal to prevent inter-task interference. However, we argue that this parameter-constraining method is detrimental to plasticity. To this end, we propose Semantic-Guided Dynamic Sparsification (SGDS), a novel method that proactively guides the activation space by governing the orientation and rank of its subspaces through targeted sparsification. Specifically, SGDS promotes knowledge transfer by encouraging similar classes to share a compact activation subspace, while simultaneously preventing interference by assigning non-overlapping activation subspaces to dissimilar classes. By sculpting class-specific sparse subspaces in the activation space, SGDS effectively mitigates interference without imposing rigid constraints on the parameter space. Extensive experiments on various benchmark datasets demonstrate the state-of-the-art performance of SGDS.
