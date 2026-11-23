---
title: "Unifying matrix completion across domains with a synthetically pretrained foundation model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06751"
tags: ["MatrixFormer", "矩阵补全", "基础模型"]
---

# Unifying matrix completion across domains with a synthetically pretrained foundation model

提出MatrixFormer，在合成低秩矩阵上预训练矩阵原生Transformer，零样本用于因果推断、表格插补与推荐补全。

[阅读原文](https://arxiv.org/abs/2610.06751)

## 内容

arXiv:2610.06751v2 Announce Type: replace-cross
Abstract: Matrix completion underlies problems from tabular imputation to causal inference. While matrix completion provides a common setup for these domains, the best methods in each domain are still specialized and do not transfer well across domains. We introduce MatrixFormer, a pre-trained matrix-native transformer that predicts a full distribution for every missing entry in a single forward pass. MatrixFormer is trained entirely on synthetic low-rank and latent-factor matrices under diverse missingness patterns. Applied zero-shot with fixed network weights, MatrixFormer achieves competitive performance on causal inference panel-data tasks, tabular imputation, and recommendation systems matrix completion. These results position MatrixFormer as a general-purpose foundation model for matrix completion.
