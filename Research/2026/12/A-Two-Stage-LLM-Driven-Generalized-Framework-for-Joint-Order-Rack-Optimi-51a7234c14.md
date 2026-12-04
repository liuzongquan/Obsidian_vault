---
title: "A Two-Stage LLM-Driven Generalized Framework for Joint Order-Rack Optimization in RMFS"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06025"
tags: ["RMFS", "订单货架优化", "LLM框架"]
---

# A Two-Stage LLM-Driven Generalized Framework for Joint Order-Rack Optimization in RMFS

提出两阶段LLM驱动框架求解订单分配与货架选择联合优化，10种配置50个用例的输出全部通过确定性校验。

[阅读原文](https://arxiv.org/abs/2612.06025)

## 内容

arXiv:2612.06025v1 Announce Type: new
Abstract: In Robotic Mobile Fulfillment Systems (RMFS), joint optimization of order assignment and rack selection (JOARS) is critical to picking efficiency. However, dynamic order volumes and workstation capacities give rise to distinct picking demand scenarios, while most existing methods are designed for a specific scenario and lack generalizability. To address this limitation, this paper proposes a two-stage LLM-driven generalized framework for JOARS. The first stage adaptively generates initial assignment solutions for both full-orders and partial-orders assignment scenarios through an agentic reasoning process. The second stage deterministically verifies candidate solutions, attempts LLM-based repair when violations are detected, and improves only verified solutions. Experiments on 50 test cases grouped into 10 configurations across two scenarios show that every final output passed deterministic verification.
