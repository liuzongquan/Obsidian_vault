---
title: "LAMaS: A Modular Platform for Learning Low-Latency Multi-Agent Orchestration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.10560"
tags: ["LAMaS", "多智能体", "低延迟编排"]
---

# LAMaS: A Modular Platform for Learning Low-Latency Multi-Agent Orchestration

提出LAMaS平台，按关键路径惩罚延迟并在线跳过未开始工作，端到端延迟降低超50%。

[阅读原文](https://arxiv.org/abs/2601.10560)

## 内容

arXiv:2601.10560v3 Announce Type: replace-cross
Abstract: In a multi-agent system (MAS), removing an expensive agent call can save tokens without making the answer arrive sooner: latency depends on the longest chain of dependent calls. We present Latency-Aware Multi-agent System (LAMaS), a modular platform for learning low-latency orchestration. A framework can send a query to LAMaS and receive an answer and execution trace, or keep its own graph builder and use the platform's latency-optimized orchestration layer. During training, the layer gives operators on the critical path the greatest latency penalty while targeting a floor on expected accuracy. During inference, a lightweight controller uses partial results to decide whether to skip work that has yet to start. Across four benchmarks, LAMaS reduces end-to-end latency by over 50% relative to the evaluated learning-based MAS baselines while maintaining competitive or better accuracy. GDesigner and AgentDropout retain their graph builders and train the controller on their own traces; both achieve lower latency across the same benchmarks.
