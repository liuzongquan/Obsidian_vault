---
title: "Composite Stability of Graph ConvNets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00213"
tags: ["图卷积", "主动学习", "复合稳定性"]
---

# Composite Stability of Graph ConvNets

提出基于可逆GCN与复合稳定性约束的骨骼动作识别主动学习框架，将启发式采样改为概率化样例设计。

[阅读原文](https://arxiv.org/abs/2612.00213)

## 内容

arXiv:2612.00213v1 Announce Type: new
Abstract: Skeleton-based action recognition has achieved remarkable progress through deep learning, yet its success remains tethered to the availability of massive, manually labeled datasets -- an acquisition process that is notoriously labor-intensive. While Active Learning (AL) has emerged as a promising strategy to mitigate this dependency, existing state-of-the-art approaches typically rely on selection heuristics that lack a rigorous theoretical foundation. In this paper, we propose a novel, label-efficient framework that shifts the paradigm from heuristic sampling to a principled probabilistic display model. Our approach adaptively designs unlabeled exemplars by optimizing a global objective that balances data representativity, diversity, and uncertainty. To ensure these exemplars remain faithful to the underlying data distribution, this design is conducted within a latent space governed by Invertible Graph Convolutional Networks (GCNs). A primary contribution of this work is the introduction of a Composite Stability constraint; by regularizing the network's global Jacobian, we preserve high expressive capacity while maintaining end-to-end stability. This allows the GCN to model complex, non-linear manifolds while ensuring the bi-directional stability required for in-distribution exemplar design. Extensive experiments on two benchmark skeleton recognition tasks showcase the effectiveness of our proposed method against the related work.
