---
title: "Counterfactual Test-Time Augmentation for Shortcut Removal in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33904"
tags: ["CTTA", "捷径去除", "Select-CTTA"]
---

# Counterfactual Test-Time Augmentation for Shortcut Removal in Language Models

提出反事实测试时增强族并按假设检验选聚合方式，逼近捷径平衡微调效果。

[阅读原文](https://arxiv.org/abs/2610.33904)

## 内容

arXiv:2610.33904v1 Announce Type: cross
Abstract: Large language models (LLMs) can exploit shortcuts, i.e., correlations present in training data that may not hold at test time. This can lead to poor predictions when correlations shift. Most existing solutions for removing shortcuts operate at training time, requiring labeled training data, model weight access, and significant computational resources. Here, we study the problem of test-time shortcut removal. We propose a family of counterfactual test-time augmentation (CTTA) methods: given an example, each method uses an auxiliary model to generate counterfactual edits in which the shortcut value is changed, and then takes a weighted average of the LLM's predictions across these edits. We prove that the optimal shortcut-invariant predictor is a member of this CTTA family, and we characterize its weights. The weights depend on the training distribution, and therefore are, in general, not identifiable from the trained model and unlabeled test data. However, we present assumptions under which the weights can be obtained using the token probabilities of the trained LLM, and propose tests to detect violations of these assumptions. We use these tests to develop Select-CTTA, an aggregate method that selects among CTTA methods. Empirically, we find that Select-CTTA outperforms test-time baselines and approaches the performance of models fine-tuned on shortcut-balanced data.
