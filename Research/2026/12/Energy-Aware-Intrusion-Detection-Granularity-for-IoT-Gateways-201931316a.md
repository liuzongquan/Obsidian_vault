---
title: "Energy-Aware Intrusion Detection Granularity for IoT Gateways"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02529"
tags: ["入侵检测", "IoT网关", "能耗建模"]
---

# Energy-Aware Intrusion Detection Granularity for IoT Gateways

研究IoT网关在二分类、攻击族、细粒度类三种检测粒度下的延迟、内存与能耗权衡。

[阅读原文](https://arxiv.org/abs/2612.02529)

## 内容

arXiv:2612.02529v1 Announce Type: cross
Abstract: As IoT deployments grow, network intrusion detection has become critical to edge security, and a gateway detector can output a binary alarm, an attack family, or a fine-grained attack class. Current studies evaluate these alternatives by predictive performance and, less often, latency and footprint. Which granularity a resource-constrained gateway should deploy under simultaneous latency, memory, and energy constraints remains unresolved, and the energy implications are largely unexplored. This paper presents an energy-aware framework for comparing label granularities on IoT gateways. It delivers a deployment-driven regime map of the three granularities under operational costs, memory budgets, serving modes, and energy constraints. A latency-based energy model is derived and validated on Raspberry Pi 4B and Pi 5 gateways. A weight-free exclusion test combining Pareto dominance with linear-cost certification removes configurations that are optimal under no cost preference. Experiments on UNSW-NB15, NF-ToN-IoT-v3, and NF-BoT-IoT-v3 with six model families show that the optimal granularity is deployment-dependent. The macro-F1 leaderboard model is rarely the least-cost choice, while all three granularities remain Pareto-optimal. Serving mode, memory, and energy constraints alter the selection, and detector energy can be inferred from latency once the gateway's power characteristics are known.
