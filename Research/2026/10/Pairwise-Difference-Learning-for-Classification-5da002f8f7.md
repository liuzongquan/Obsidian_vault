---
title: "Pairwise Difference Learning for Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2406.20031"
tags: ["PDL", "成对差分学习", "分类元学习"]
---

# Pairwise Difference Learning for Classification

将成对差分学习扩展至分类，学习预测实例对结果差异并平均，大规模实验优于现有方法并发布Python包。

[阅读原文](https://arxiv.org/abs/2406.20031)

## 内容

arXiv:2406.20031v2 Announce Type: replace-cross
Abstract: Pairwise difference learning (PDL) has recently been introduced as a new meta-learning technique for regression. Instead of learning a mapping from instances to outcomes in the standard way, the key idea is to learn a function that takes two instances as input and predicts the difference between the respective outcomes. Given a function of this kind, predictions for a query instance are derived from every training example and then averaged. This paper extends PDL toward the task of classification and proposes a meta-learning technique for inducing a PDL classifier by solving a suitably defined (binary) classification problem on a paired version of the original training data. We analyze the performance of the PDL classifier in a large-scale empirical study and find that it outperforms state-of-the-art methods in terms of prediction performance. Last but not least, we provide an easy-to-use and publicly available implementation of PDL in a Python package.
