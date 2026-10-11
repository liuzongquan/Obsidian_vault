---
title: "Recursive Self-Improvement through Multi-Agent Self-Supervision"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 81
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12176"
tags: ["MASS", "多智能体", "递归自改进"]
---

# Recursive Self-Improvement through Multi-Agent Self-Supervision

MASS交替优化多Agent工作流与自生成轨迹微调，Qwen3.6-27B在开放基准上每token性能提升1.2-1.6倍。

[阅读原文](https://arxiv.org/abs/2610.12176)

## 内容

arXiv:2610.12176v1 Announce Type: new
Abstract: Recursive self-improvement (RSI) of a model on non-verifiable tasks, such as open-ended research, faces a supervision bottleneck when its outputs exceed what even human experts can reliably assess, leaving the model itself (optimizee) as the best available optimizer and evaluator. However, a single model instance struggles to critique and improve its own complex reasoning under this homogeneous loop. To address this, we propose Multi-Agent Self-Supervision (MASS), an RSI method that alternates between evolutionary workflow optimization and supervised fine-tuning on self-generated trajectories. Guided by early findings that multi-agent topologies excel at complex reasoning, MASS prompts a single base model to iteratively propose, execute, and self-evaluate multi-agent workflows. Through an evolutionary search constrained by structural guardrails, the model optimizes these computational-graph-like orchestrations, discovering the most effective distinct roles and information routing for a given task. Over two MASS cycles with Qwen3.6-27B, the model achieves 1.2-1.6x higher performance per output tokens on four open-ended public benchmarks. Because the improved model subsequently acts as a better optimizer and evaluator, this alternating framework enables a continuous, recursive bootstrapping of the model's capabilities. Moreover, multi-agent traces are also more training-efficient: a student trained on them outperforms a single-agent student trained on 1.4x more training tokens. These findings suggest that jointly learning orchestration and bounded subagent execution from multi-agent trajectories can provide an effective signal for RSI.
