---
title: "How Much of Your VLA Is kNN"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13160"
tags: ["VLA", "kNN检索", "LIBERO"]
---

# How Much of Your VLA Is kNN

发现检索近邻示范并复用动作块在LIBERO上达91.7%成功率，并提出LAC指标衡量局部动作一致性。

[阅读原文](https://arxiv.org/abs/2611.13160)

## 内容

arXiv:2611.13160v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models now exceed 95% success on the LIBERO simulation benchmark, yet it remains unclear how much of this performance requires generalization beyond the training demonstrations. In this work, we show that retrieving nearby demonstrations and reusing their action chunks achieves a success rate of 91.7 % on LIBERO without policy training. Under LIBERO-Plus perturbations, retrieval shows the smallest drop of all evaluated policies. Across nine publicly available VLAs, fine-tuning mostly makes the vision-language backbone a better retrieval key, and the actions of the VLAs remain close to the demonstrations. In addition, we introduce Local Action Consistency (LAC), an offline metric that measures whether nearby observations in representation space are also associated with similar future actions. We show that LAC tracks the success rate of retrieval and can guide the training of a retrieval key. Our evaluation and source code are available at https://github.com/sereact/lerobot\_knn.
