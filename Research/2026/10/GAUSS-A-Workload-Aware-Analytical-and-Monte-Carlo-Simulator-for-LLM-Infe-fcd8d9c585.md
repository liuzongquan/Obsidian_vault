---
title: "GAUSS: A Workload-Aware Analytical and Monte-Carlo Simulator for LLM Inference Serving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37989"
tags: ["GAUSS", "推理服务", "TTFT"]
---

# GAUSS: A Workload-Aware Analytical and Monte-Carlo Simulator for LLM Inference Serving

GAUSS用解析与蒙特卡洛模拟预测LLM推理的TTFT、TBT分布和可持续请求率，支持未部署配置的容量规划。

[阅读原文](https://arxiv.org/abs/2610.37989)

## 内容

arXiv:2610.37989v1 Announce Type: new
Abstract: Large language model (LLM) inference has become an operational workload that fleets must provision, monitor, and bill against latency service-level objectives (SLOs). A single throughput number cannot answer the questions operators actually face, because generative serving couples two phases with very different service characteristics, continuous batching reshapes the effective service process, and user-visible tail latency can degrade long before aggregate throughput saturates. We present GAUSS, a workload-aware analytical and Monte-Carlo simulator that predicts the full distributions of time-to-first-token (TTFT) and time-between-tokens (TBT), together with the sustainable request rate, for a given workload, engine, and accelerator. GAUSS pairs calibrated, phase-specific latency surfaces for prefill and decode with a Lindley-recurrence model of queueing under stochastic arrivals and estimates performance by ensemble Monte-Carlo sampling rather than by replaying a single trace. This lets GAUSS reason about workloads, routing policies, and hardware that have never been deployed, and to capture the latency tails that trace-driven simulators systematically under-sample. We describe the model and show how it supports operating-point selection, traffic segmentation, and shortest-remaining-processing-time scheduling capacity questions that trace-driven simulators cannot address.
