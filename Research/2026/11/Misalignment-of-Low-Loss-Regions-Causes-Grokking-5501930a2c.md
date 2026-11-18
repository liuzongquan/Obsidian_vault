---
title: "Misalignment of Low-Loss Regions Causes Grokking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.00620"
tags: ["Grokking", "低损失区域", "模式连通性"]
---

# Misalignment of Low-Loss Regions Causes Grokking

提出基于模式连通性的分析框架，认为grokking源于训练与验证低损失区域不对齐。

[阅读原文](https://arxiv.org/abs/2610.00620)

## 内容

arXiv:2610.00620v2 Announce Type: replace-cross
Abstract: Grokking refers to the delayed emergence of validation-set generalization after a model has already overfit the training set. Although first observed in small algorithmic tasks trained with transformers, its underlying mechanism remains unsettled. In this work, we develop an analysis framework based on mode connectivity and the geometry of low-loss regions. The framework predicts that the standard modular-arithmetic setting does not always produce grokking: under a symmetry-preserving train/validation split, we observe a stable anti-grokking case in which validation performance does not recover. This counterexample challenges several existing correlational explanations of grokking. More broadly, our analysis framework and results further suggest that grokking arises when the low-loss regions induced by the training and validation partitions are misaligned. Once these regions become well aligned, training hyperparameters alone cannot produce grokking and the observed dynamics collapse to either trainable or non-trainable behavior.
