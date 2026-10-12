---
title: "ARTIS: Agentic Risk-Aware Test-Time Scaling via Iterative Simulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.01709"
tags: ["ARTIS", "测试时扩展", "风险感知仿真"]
---

# ARTIS: Agentic Risk-Aware Test-Time Scaling via Iterative Simulation

提出ARTIS智能体风险感知测试时扩展，用仿真探索替代真实执行，并提出侧重失败动作的风险感知模拟器。

[阅读原文](https://arxiv.org/abs/2602.01709)

## 内容

arXiv:2602.01709v3 Announce Type: replace
Abstract: Current test-time scaling (TTS) techniques enhance large language model (LLM) performance by allocating additional computation at inference time, yet they remain insufficient for agentic settings, where actions directly interact with external environments and their effects can be irreversible and costly. We propose ARTIS, Agentic Risk-Aware Test-Time Scaling via Iterative Simulation, a framework that decouples exploration from commitment by enabling test-time exploration through simulated interactions prior to real-world execution. This design allows extending inference-time computation to improve action-level reliability and robustness without incurring environmental risk. We further show that naive LLM-based simulators struggle to capture rare but high-impact failure modes, substantially limiting their effectiveness for agentic decision making. To address this limitation, we introduce a risk-aware tool simulator that emphasizes fidelity on failure-inducing actions via targeted data generation and rebalanced training. Experiments on multi-turn and multi-step agentic benchmarks demonstrate that iterative simulation substantially improves agent reliability, and that risk-aware simulation is essential for consistently realizing these gains across models and tasks.
