---
title: "The Shadow Price of Intelligence: Quality Degradation and Retry Feedback in LLM Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.23986"
tags: ["推理服务", "质量降级", "重试反馈"]
---

# The Shadow Price of Intelligence: Quality Degradation and Retry Feedback in LLM Inference

将LLM推理服务建模为服务质量控制问题，分析降级路由引发重试导致的拥塞与按类定价。

[阅读原文](https://arxiv.org/abs/2608.23986)

## 内容

arXiv:2608.23986v4 Announce Type: replace-cross
Abstract: Large language model providers are compute constrained, and a common response to congestion is to degrade service: route queries to smaller models, cut reasoning budgets, or shorten context windows. A user who receives an unsatisfactory answer either retries, adding load while the system is busy, or abandons, possibly as churn. We model inference serving as a control problem in which service quality is the provider's decision. A two-regime fluid approximation with retries folded into the service rate gives closed-form trajectories and crossing times, so the dynamic program over quality tiers needs no simulation. We characterize a region in which a weaker tier uses less energy per task but more capacity per task, and show that in the fluid model reactive throttling to such a tier can keep the queue from draining. With heterogeneous customers the problem is a transportation problem with retry-inflated capacity coefficients; optimal routing follows a $c\mu$-type index, and the dual of the capacity constraint gives the marginal cost of one more query by class and time. We illustrate the method on five instances calibrated to public benchmark data.
