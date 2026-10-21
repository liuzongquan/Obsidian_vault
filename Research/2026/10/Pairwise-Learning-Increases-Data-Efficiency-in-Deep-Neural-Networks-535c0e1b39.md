---
title: "Pairwise Learning Increases Data Efficiency in Deep Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27669"
tags: ["成对学习", "数据效率", "UTKFace"]
---

# Pairwise Learning Increases Data Efficiency in Deep Neural Networks

提出成对比较回归框架，在UTKFace上仅用ResNet10达3.64年MAE，分类任务准确率最高提升5.2%。

[阅读原文](https://arxiv.org/abs/2610.27669)

## 内容

arXiv:2610.27669v1 Announce Type: cross
Abstract: Deep neural networks often fail at small-sample regression, collapsing to low-variance predictions that miss individual differences. Here, we introduce a pairwise comparison framework that reframes regression as aggregated relative rankings. This method improves data efficiency across model architectures and dataset sizes. On the UTKFace dataset (23k images), pairwise learning generates over one billion training comparisons without additional supervision. The paired ranking allows a lightweight ResNet10 trained from scratch on home hardware to achieve a 3.64-year MAE-surpassing previous models, including those with large-scale pretraining. For classification into categories, pairwise supervision consistently outperforms an otherwise identical 10-way crossentropy model on STL10 with 500-2000 labeled examples, improving accuracy by up to 5.2%. Overall, pairwise supervision enhances data efficiency and enables strong regression and classification performance when labeled data are limited, particularly in clinical settings.
