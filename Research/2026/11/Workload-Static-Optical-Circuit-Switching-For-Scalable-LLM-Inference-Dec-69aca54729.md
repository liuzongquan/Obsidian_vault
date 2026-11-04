---
title: "Workload-Static Optical Circuit Switching For Scalable LLM Inference Decode"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05104"
tags: ["光电路交换", "LLM解码", "MoE推理"]
---

# Workload-Static Optical Circuit Switching For Scalable LLM Inference Decode

按部署静态配置光电路并与模型并行协同设计，576加速器规模下交互性提升65%、能效提升119%。

[阅读原文](https://arxiv.org/abs/2611.05104)

## 内容

arXiv:2611.05104v1 Announce Type: cross
Abstract: LLM inference decode executes fine-grained collectives whose latency directly limits per-user interactivity, yet scale-up fabrics are still built from electronic packet switches designed for training. We observe that, for a given model deployment and parallelization, the communication structure of decode is fixed, and propose workload-static optical circuit switching (OCS): circuits are configured once per deployment, co-designed with model parallelism and with topology-aware collective schedules that turn spare accelerator ports into fewer communication phases or higher bandwidth. We evaluate this design with GXNET, a graph-based workload emulator coupled to analytical and flit-level network models grounded in hardware measurements. In a 576-accelerator scale-up domain serving 5T-parameter MoE models with up to 5M tokens of context, all-OCS fabrics improve interactivity by up to 65% and energy efficiency by up to 119% over 4:1 oversubscribed packet-switched fabrics.
