---
title: "DuoMI: Dual Mutual Information Regularization for Expert Reuse in Looped Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33952"
tags: ["DuoMI", "专家复用", "循环MoE"]
---

# DuoMI: Dual Mutual Information Regularization for Expert Reuse in Looped Transformers

提出DuoMI双互信息正则调节循环MoE专家路由，不增参数，在15个下游任务上将平均分从50.08%提升至51.82%。

[阅读原文](https://arxiv.org/abs/2611.33952)

## 内容

arXiv:2611.33952v1 Announce Type: cross
Abstract: We introduce Dual Mutual Information Regularization (DuoMI), a method for regulating expert routing across rounds in looped mixture-of-experts (MoE) Transformers. When two rounds of computation share an expert pool, their routers may favor different expert subsets, limiting the reuse of individual expert parameters across rounds. Even when aggregate expert usage is identical across rounds, we would still prefer each token to retain some experts while switching to others. DuoMI addresses both aspects of routing: it uses round-level marginal mutual information to limit the dependence of aggregate expert usage on the round, and token-level conditional mutual information to penalize average cross-round routing changes that fall outside a target interval. During training, DuoMI computes differentiable penalties from soft routing distributions over all experts. It adds no model parameters and leaves sparse Top-$k$ routing strategy unchanged at inference. On a looped OLMoE backbone in which paired adjacent layers share experts, DuoMI improves the average score across $15$ downstream tasks from $50.08\%$ to $51.82\%$, a gain of $1.74$ percentage points over the looped baseline.
