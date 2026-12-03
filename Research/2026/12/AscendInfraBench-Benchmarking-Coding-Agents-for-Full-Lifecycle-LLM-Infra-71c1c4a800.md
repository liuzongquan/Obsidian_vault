---
title: "AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03065"
tags: ["昇腾NPU", "编码Agent", "基础设施基准"]
---

# AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs

构建Ascend NPU上24项全生命周期LLM基础设施任务基准，评估9个编码Agent共216次运行。

[阅读原文](https://arxiv.org/abs/2612.03065)

## 内容

arXiv:2612.03065v1 Announce Type: new
Abstract: We introduce a task construction method for evaluating coding agents on full-lifecycle LLM infrastructure engineering. Each task fixes the model workload, required computation, state transitions, and performance objectives while leaving implementation choices open. Using this method, we construct AscendInfraBench: 24 tasks on Ascend NPUs across Pre-Training, Reinforcement Learning (RL) Training, and Serving, spanning 4 engineering scopes---Implementation Optimization, Joint Optimization, Model Adaptation, and Open Build. We evaluate 9 agents in 216 runs under a 2-hour development budget per task, analyzing correctness and performance improvement. Our study yields 3 findings: (1) Agents can already optimize supplied implementations, integrate new models, and independently build complete infrastructure, yet these scopes test distinct engineering capabilities---agents show different strengths in correct delivery and speedup across Pre-Training, RL Training, and Serving. (2) Development trajectories reveal agents choosing system architectures, diagnosing bottlenecks and correctness bugs, and using runtime feedback to validate or revise their designs. (3) Performance optimization often changes how computation, state transitions, and execution dependencies are implemented, and agents still struggle to achieve real speedups while preserving correctness. This weakness is particularly pronounced in RL Training, where model computation, training updates, weight transfer, and subsequent generation must be correctly integrated. https://ascendinfrabench.github.io/
