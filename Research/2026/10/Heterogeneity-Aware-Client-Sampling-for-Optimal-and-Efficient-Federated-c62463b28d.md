---
title: "Heterogeneity-Aware Client Sampling for Optimal and Efficient Federated Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.11304"
tags: ["FedACS", "联邦学习", "异构客户端采样"]
---

# Heterogeneity-Aware Client Sampling for Optimal and Efficient Federated Learning

提出FedACS客户端采样方法，从理论上消除通信与计算异构导致的目标不一致，收敛率O(1/√R)。

[阅读原文](https://arxiv.org/abs/2505.11304)

## 内容

arXiv:2505.11304v4 Announce Type: replace-cross
Abstract: Federated learning (FL) commonly involves clients with diverse communication and computational capabilities. Such heterogeneity can significantly distort the optimization dynamics and lead to objective inconsistency, where the global model converges to an incorrect stationary point potentially far from the pursued optimum. Despite its critical impact, the joint effect of communication and computation heterogeneity has remained largely unexplored, due to the intrinsic complexity of their interaction. In this paper, we reveal the fundamentally distinct mechanisms through which heterogeneous communication and computation drive inconsistency in FL. To the best of our knowledge, this is the first unified theoretical analysis of general heterogeneous FL, offering a principled understanding of how these two forms of heterogeneity jointly distort the optimization trajectory under arbitrary choices of local solvers. Motivated by these insights, we propose Federated Heterogeneity-Aware Client Sampling, FedACS, a universal method to eliminate all types of objective inconsistency. We theoretically prove that FedACS converges to the correct optimum at a rate of $O(1/\sqrt{R})$, even in dynamic heterogeneous environments. Extensive experiments across multiple datasets show that FedACS outperforms state-of-the-art and category-specific baselines by 4.3%-36%, while reducing communication costs by 22%-89% and computation loads by 14%-105%, respectively.
