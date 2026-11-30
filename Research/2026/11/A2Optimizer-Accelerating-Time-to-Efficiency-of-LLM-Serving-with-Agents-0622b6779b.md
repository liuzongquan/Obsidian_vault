---
title: "A2Optimizer: Accelerating Time-to-Efficiency of LLM Serving with Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36831"
tags: ["A2Optimizer", "LLM推理服务", "性能模拟"]
---

# A2Optimizer: Accelerating Time-to-Efficiency of LLM Serving with Agents

A2Optimizer把编码智能体与性能模拟器A2Sim结合，将多数候选在CPU仿真中评估，减少GPU基准测试以缩短LLM服务优化的达效时间。

[阅读原文](https://arxiv.org/abs/2611.36831)

## 内容

arXiv:2611.36831v1 Announce Type: new
Abstract: Serving large language models (LLMs) efficiently is a recurring, time-critical optimization problem: each new model, hardware platform, and workload reopens the search for the serving configuration and code that maximize tokens per GPU under a latency objective. We call the time this search takes to reach a competitive operating point the time-to-efficiency of a deployment. The search is increasingly delegated to AI coding agents, yet writing code is no longer what limits time-to-efficiency. Every optimization candidate must be benchmarked end to end on GPUs that could otherwise serve traffic, and new candidates for coding agents cannot start until these benchmarks finish. This paper presents A2Optimizer, an Agentic AI based serving-stack Optimizer that shortens time-to-efficiency by removing most of this GPU benchmarking from the optimization loop. A2Optimizer couples coding agents with A2Sim, our performance simulator, which serves as a surrogate for the target LLM serving infrastructure. Most candidates are thus evaluated in simulation on CPUs, and GPUs are needed mainly for validation, which lets A2Optimizer substantially reduce time-to-efficiency compared with a baseline agent loop for optimizing LLM serving.
