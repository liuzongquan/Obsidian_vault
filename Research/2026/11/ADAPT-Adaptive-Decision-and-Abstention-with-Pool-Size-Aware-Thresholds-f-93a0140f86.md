---
title: "ADAPT: Adaptive Decision and Abstention with Pool-Size-Aware Thresholds for Service Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25754"
tags: ["ADAPT", "服务路由", "拒识阈值"]
---

# ADAPT: Adaptive Decision and Abstention with Pool-Size-Aware Thresholds for Service Routing

提出ADAPT服务路由，用候选池规模感知阈值实现弃权回退。

[阅读原文](https://arxiv.org/abs/2611.25754)

## 内容

arXiv:2611.25754v1 Announce Type: new
Abstract: Retrieval-based classifiers efficiently route queries to specialised services, but they typically select a candidate even when no suitable service exists. We introduce Adaptive Decision and Abstention with Pool-Size-Aware Thresholds for Service Routing (ADAPT), a lightweight routing architecture with an explicit fallback option that enables queries to abstain from specialist selection. ADAPT uses the separation between the highest relevance score and the candidate score distribution as routing confidence. Experiments across retrieval models and increasing numbers of services reveal a consistent empirical behaviour: the confidence distribution changes systematically with candidate-pool size K, making fixed abstention thresholds increasingly miscalibrated. ADAPT addresses this effect with a K-aware threshold that adapts as services are added without classifier retraining. Evaluation across two specialist datasets shows that this simple mechanism provides an effective accuracy-cost trade-off compared with generative LLM routing, supporting lightweight and dynamically extensible service-routing architectures.
