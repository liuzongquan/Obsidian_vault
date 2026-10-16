---
title: "NeoHorse-1: Towards Recursive Self-Improvement via Agentic Post-Training with Routing Harness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.08183"
tags: ["NeoHorse-1", "递归自改进", "Agent后训练"]
---

# NeoHorse-1: Towards Recursive Self-Improvement via Agentic Post-Training with Routing Harness

提出NeoHorse-1，通过智能路由与Agent后训练构建评估-选择-更新闭环，11个基准宏平均提升。

[阅读原文](https://arxiv.org/abs/2609.08183)

## 内容

arXiv:2609.08183v2 Announce Type: replace
Abstract: Recursive self-improvement (RSI) requires a concrete mechanism through which an AI system observes its capabilities and converts that evidence into the next round of learning. We present NeoHorse-1, a family of agent-native models developed to explore this path through agentic post-training. Our system combines a heterogeneous model pool with intelligent routing, recording the predicted capability demand, selected service tier, and subsequent interaction for each user turn. These records are converted into training examples that preserve interleaved reasoning, tool calls, and harness context, and are admitted through structural validation, six-dimensional semantic evaluation, and subscene-level labeling. Routing signals organize supervised fine-tuning into a three-stage curriculum and extend to routing-guided on-policy distillation, where a teacher supervises student-generated responses under the same progression. Capability-guided allocation then converts evaluation feedback into the next training mixture, closing an evaluation-selection-update loop in which what the system learns to do shapes what it learns from next. Across eleven benchmarks covering harness-based agents, tool use, coding, and instruction following, post-training raises the macro-average from 58.94 to 64.87 at 4B and from 65.60 to 69.04 at 9B, substantially narrowing the aggregate gap between the post-trained 4B model and the 9B base model. We further adapt NeoHorse-1-4B into NeoHorse-Jev-4B, a prefill-only model that returns structured decisions and probabilities for agent workflows. NeoHorse-1 provides an initial prototype of this feedback-driven process and a path toward harness-mediated RSI across successive iterations.
