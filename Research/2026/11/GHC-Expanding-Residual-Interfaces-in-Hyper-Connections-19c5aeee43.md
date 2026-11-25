---
title: "GHC:Expanding Residual Interfaces in Hyper-Connections"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31350"
tags: ["GHC", "超连接", "训练效率"]
---

# GHC:Expanding Residual Interfaces in Hyper-Connections

提出分组超连接GHC，沿注意力头或FFN通道分组给予不同流混合与加权聚合，训练效率比Pre-Norm高35%、比IHC高10%。

[阅读原文](https://arxiv.org/abs/2611.31350)

## 内容

arXiv:2611.31350v1 Announce Type: cross
Abstract: Hyper-Connections expand residual capacity across parallel streams, yet restrict every branch to narrow read and write interfaces: each branch still reads a single stream mixture and writes scaled copies of one output vector to all streams. To lift this bottleneck, we propose Grouped Hyper-Connections (GHC). By partitioning each branch into parallel groups along attention heads or FFN channels, GHC supplies each group with a distinct stream mixture and aggregates their separate outputs into each stream with learned weights. Extensive experiments across dense and Mixture-of-Experts (MoE) models show that GHC consistently improves upon Identity Hyper-Connections (IHC) with negligible parameter and memory-access overhead, increasing training efficiency by 35% over Pre-Norm and 10% over IHC. Moreover, expanding residual interfaces overcomes the diminishing returns of adding streams, allowing wider residual states to yield further gains.
