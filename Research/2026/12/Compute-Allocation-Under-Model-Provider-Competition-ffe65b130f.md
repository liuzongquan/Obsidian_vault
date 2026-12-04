---
title: "Compute Allocation Under Model-Provider Competition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04374"
tags: ["算力分配", "推理延迟", "竞争博弈"]
---

# Compute Allocation Under Model-Provider Competition

用双寡头博弈研究模型厂商在训练与推理之间的算力分配，发现低预算方可借对手拥塞获客并改变高预算方投入。

[阅读原文](https://arxiv.org/abs/2612.04374)

## 内容

arXiv:2612.04374v1 Announce Type: cross
Abstract: Competition among LLM providers hinges not only on model accuracy, but also on latency of serving user requests, which worsens as user demand creates congestion. This creates a feedback loop between providers' compute allocation decisions, user demand, and the value of investing in inference capacity. We study this interaction through a stylized game in which two providers allocate fixed compute between training better models and reducing inference latency, while a population of users chooses between the providers based on the resulting accuracy and latency. In equilibrium, a lower-budget provider can attract users despite its compute disadvantage by exploiting congestion faced by its higher-budget competitor. This competitive pressure also reshapes how providers allocate compute. We show that relative to a symmetric baseline where providers have equal compute resources, the higher-budget provider allocates less to improving model accuracy when both providers remain viable. Finally, holding aggregate compute fixed, we characterize when an unequal distribution of compute strictly reduces equilibrium user utility. Together, our results illustrate how congestion and competition shape providers' allocation of compute between model quality and inference capacity, with consequences for provider viability, model capabilities, and user welfare.
