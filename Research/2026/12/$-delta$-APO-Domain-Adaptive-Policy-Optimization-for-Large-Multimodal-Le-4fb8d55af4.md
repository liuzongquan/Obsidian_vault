---
title: "$\\delta$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02008"
tags: ["δ-APO", "域自适应", "策略优化"]
---

# $\delta$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning

提出域自适应策略优化，用源域标注与目标无标注输入构造域差异与兼容性奖励，在多模态域自适应基准取得SOTA。

[阅读原文](https://arxiv.org/abs/2612.02008)

## 内容

arXiv:2612.02008v1 Announce Type: cross
Abstract: Large Multimodal Models (LMMs) encounter distribution shifts when deployed in environments without target response annotations. Unsupervised domain adaptation addresses this setting, but adapting variable-length responses requires feedback that guides transfer while preserving multimodal correctness. To address this problem, we propose Domain-Adaptive Policy Optimization DAPO or ($\delta$-APO), which derives sequence-level rewards from labeled source pairs and unlabeled target inputs without a learned reward model. Our $\delta$-APO approach presents two complementary signals: a domain discrepancy reward that guides target behavior toward correct source behavior, and a compatibility reward that discourages input-inconsistent alignment. Both arise as analytical witnesses of explicit Maximum Mean Discrepancy objectives over frozen reference-model representations. Group Relative Policy Optimization uses these rewards to update the LMM without human preferences or a learned value function. We establish that the dual rewards recover the adaptation policy gradient, characterize compatibility separation, and derive a target-risk bound under behavior sufficiency. Experimental results across different multimodal domain adaptation benchmarks show the State-of-the-Art (SOTA) performance of our proposed method.
