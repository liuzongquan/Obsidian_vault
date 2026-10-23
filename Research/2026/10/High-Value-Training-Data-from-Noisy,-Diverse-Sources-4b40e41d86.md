---
title: "High-Value Training Data from Noisy, Diverse Sources"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30421"
tags: ["数据加权", "元梯度", "奖励模型"]
---

# High-Value Training Data from Noisy, Diverse Sources

用元梯度学习可泛化的参数化数据加权规则，在奖励建模中让人类与合成监督混合优于任一单一来源。

[阅读原文](https://arxiv.org/abs/2610.30421)

## 内容

arXiv:2610.30421v1 Announce Type: cross
Abstract: Training state-of-the-art models increasingly requires learning from large, heterogeneous datasets whose examples vary in quality, domain relevance, and source of supervision. Dataweighting---assigning different weights to training examples---offers a general way to control how such data influences training, but learning effective weights at scale remains challenging. We develop a scalable approach to learning dataweights: given a small, high-quality target dataset, we use metagradients through the training process to efficiently optimize training-example weights directly for performance on the target domain. To scale beyond a fixed dataset and model, we learn parametric weighting rules that generalize to new and streaming examples and transfer from smaller models to substantially larger ones. We study reward modeling as a prototypical application, where preference data may be noisy, adversarial, synthetic, or mismatched with the target domain. Learned dataweights improve held-out performance, automatically adapt reward models to specialized domains, and allow mixtures of human and synthetic supervision to outperform either source alone.
