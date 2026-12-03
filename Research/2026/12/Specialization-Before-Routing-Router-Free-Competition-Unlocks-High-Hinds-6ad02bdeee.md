---
title: "Specialization Before Routing: Router-Free Competition Unlocks High Hindsight Performance in Mixture-of-Experts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03136"
tags: ["MoE", "专家专精", "无路由竞争"]
---

# Specialization Before Routing: Router-Free Competition Unlocks High Hindsight Performance in Mixture-of-Experts

提出SPAR训练流程让MoE专家高度专精，论证最优分配下集体预测能力显著优于常规训练专家集。

[阅读原文](https://arxiv.org/abs/2612.03136)

## 内容

arXiv:2612.03136v1 Announce Type: new
Abstract: Mixture-of-Experts (MoE) was originally proposed to improve the overall performance of a model through a division of labor in which each expert handles the inputs for which it is best suited. Recent MoE-based large language models, however, have adopted this architecture primarily for its computational efficiency, training the experts jointly with sparse routers. Previous studies have provided evidence that routed MoEs are suboptimal in terms of predictive performance; the routed expert is often not even the best predictor for the inputs assigned to them, influenced more by the inherent geometry of the hidden states. We show that there is in fact substantial room for further improvement in expert specialization. Through SPAR$\_{M@K}$, our training procedure, we obtain a set of highly specialized experts with strong predictive ability---a set in which each expert excels over the others in its own area of expertise, and whose collective predictive ability far surpasses that of otherwise-trained expert-set when each expert is assigned optimally. We investigate this phenomenon in both next-token prediction and downstream tasks. Our study suggests that expert specialization can still be key to improving the performance of large language models and that substantial room remains for further research in this direction.
