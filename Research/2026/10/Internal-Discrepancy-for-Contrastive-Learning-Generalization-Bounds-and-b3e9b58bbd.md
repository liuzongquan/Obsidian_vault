---
title: "Internal Discrepancy for Contrastive Learning: Generalization Bounds and Downstream Behaviors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32729"
tags: ["内部差异度量", "泛化界", "对比学习"]
---

# Internal Discrepancy for Contrastive Learning: Generalization Bounds and Downstream Behaviors

提出内部差异度量并证明对比学习的泛化界，据此引入松弛k-means损失，分析类别不平衡下的下游表现。

[阅读原文](https://arxiv.org/abs/2610.32729)

## 内容

arXiv:2610.32729v1 Announce Type: cross
Abstract: Contrastive learning has emerged as a popular paradigm for training representation models. While prior studies pursue more practical and less restrictive assumptions to enhance theoretical understanding of contrastive learning, they essentially describe the interconnections among representations within the data or induced by the function class. To encapsulate these assumptions, we propose the measure of internal discrepancy that quantifies the difference between the mean representation of positive samples and latent cluster centers. We then prove an internal discrepancy-aware generalization bound for downstream supervised tasks following contrastive learning, without requiring additional assumptions. This generalization bound not only serves as a unifying framework connecting various assumptions but also motivates us to further reduce the internal discrepancy, thereby introducing the relaxed k-means loss as an approximation. Moreover, we investigate the downstream behaviors of contrastive learning from the perspective of contrastive learning-incurred supervised losses. In the presence of class imbalance, we shed light on why contrastive learning can facilitate imbalanced learning. Finally, we investigate the optimality of these incurred supervised losses, proving several intriguing properties.
