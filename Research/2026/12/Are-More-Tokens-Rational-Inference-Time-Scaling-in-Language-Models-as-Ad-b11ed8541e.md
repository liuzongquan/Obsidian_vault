---
title: "Are More Tokens Rational? Inference-Time Scaling in Language Models as Adaptive Resource Rationality"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.10329"
tags: ["推理时扩展", "资源理性", "LRM"]
---

# Are More Tokens Rational? Inference-Time Scaling in Language Models as Adaptive Resource Rationality

用变量归因任务研究推理时扩展，发现IT模型与LRM均会随复杂度从暴力转向解析策略。

[阅读原文](https://arxiv.org/abs/2602.10329)

## 内容

arXiv:2602.10329v2 Announce Type: replace-cross
Abstract: Human reasoning is shaped by resource rationality -- optimizing performance under constraints. Recently, inference-time scaling has emerged as a powerful paradigm to improve the reasoning performance of Large Language Models by expanding test-time computation. Specifically, instruction-tuned (IT) models explicitly generate long reasoning steps during inference, whereas Large Reasoning Models (LRMs) are trained by reinforcement learning to discover reasoning paths that maximize accuracy. However, it remains unclear whether resource-rationality can emerge from such scaling without explicit reward related to computational costs. We introduce a Variable Attribution Task in which models infer which variables determine outcomes given candidate variables, input-output trials, and predefined logical functions. By varying the number of candidate variables and trials, we systematically manipulate task complexity. Both models exhibit a transition from brute-force to analytic strategies as complexity increases. IT models degrade on XOR and XNOR functions, whereas LRMs remain robust. These findings suggest that models can adjust their reasoning behavior in response to task complexity, even without explicit cost-based reward. It provides compelling evidence that resource rationality is an emergent property of inference-time scaling itself.
