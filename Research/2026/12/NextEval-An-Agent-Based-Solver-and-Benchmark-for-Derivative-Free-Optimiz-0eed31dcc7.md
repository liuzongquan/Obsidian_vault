---
title: "NextEval: An Agent-Based Solver and Benchmark for Derivative-Free Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36553"
tags: ["NextEval", "无导数优化", "LLM代理求解"]
---

# NextEval: An Agent-Based Solver and Benchmark for Derivative-Free Optimization

提出由LLM代理选择与切换有状态数值方法的无导数优化求解器NextEval，并配套基准协议，在十变量问题上评估效率优于基线。

[阅读原文](https://arxiv.org/abs/2610.36553)

## 内容

arXiv:2610.36553v2 Announce Type: replace-cross
Abstract: Derivative-free optimization (DFO) addresses problems where derivatives are unavailable or costly to obtain. This setting often arises in simulation-based and experimental applications, where evaluating the black-box objective can itself be costly. Thus, it remains a central challenge in DFO to effectively exploit accumulated observations to select informative evaluation points under a limited budget. In this light, we introduce the NextEval solver, an agent-based DFO solver, which integrates the capabilities of a large language model (LLM) to guide the sequential selection of evaluation points. Specifically, we establish a system that combines an LLM agent with a numerical environment. The environment provides tools for analyzing past evaluations and executing numerical methods, while maintaining a shared evaluation history and method-specific state to support continuation across method switches. Using observations and tool feedback, the LLM agent selects tools, configures their parameters, and allocates the evaluation budget, while numerical methods compute and evaluate most candidate points. To our knowledge, this is the first DFO solver in which an LLM agent selects, configures, and switches among stateful numerical methods within one solve; a fixed textbook policy acting in the same decision space serves as the comparator. Building on this system, we also introduce NextEval Bench, a benchmark protocol for comparing agent configurations on shared DFO tasks under matched evaluation budgets and information constraints. Numerical results demonstrate that the NextEval solver with a strong LLM outperforms the state-of-the-art DFO baselines in function-evaluation efficiency on problems with up to ten variables. With the same LLM, on problems with up to 20 variables, including eight problems never used in development, the agent also outperforms the textbook policy over the same actions.
