---
title: "How Classifier Features Transfer to Downstream: An Asymptotic Analysis in a Two-Layer Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39441"
tags: ["特征迁移", "理论分析", "聚类"]
---

# How Classifier Features Transfer to Downstream: An Asymptotic Analysis in a Two-Layer Model

在两层模型下渐近分析分类器特征迁移，指出训练类与输入分布相似度决定聚类效果。

[阅读原文](https://arxiv.org/abs/2611.39441)

## 内容

arXiv:2611.39441v1 Announce Type: cross
Abstract: Neural networks learn effective feature representations, which can be transferred to new tasks without additional training. While larger datasets are known to improve feature transfer, the theoretical conditions for the success of such transfer remain unclear. This work investigates feature transfer in networks trained for classification to identify the conditions that enable effective clustering in unseen classes. We first reveal that higher similarity between training and unseen distributions leads to improved Cohesion and Separability. We then show that feature expressiveness is enhanced when inputs are similar to the training classes, while the features of irrelevant inputs remain indistinguishable. We validate our analysis on synthetic and benchmark datasets, including CAR, CUB, SOP, ISC, and ImageNet. Our analysis highlights the importance of the similarity between training classes and the input distribution for successful feature transfer.
