---
title: "IneqAgent: Agentic Inequality Proving in Lean with Symbolic Computation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20681"
tags: ["IneqAgent", "Lean4", "不等式证明"]
---

# IneqAgent: Agentic Inequality Proving in Lean with Symbolic Computation

论文提出 IneqAgent 结合 LLM 与符号计算在 Lean4 中证明不等式，四个基准上 186 题解出 175 题（94.09%）。

[阅读原文](https://arxiv.org/abs/2610.20681)

## 内容

arXiv:2610.20681v1 Announce Type: new
Abstract: Formal inequality proving requires mathematical reasoning and exact computation, often connected through intermediate lemmas and goal reformulations. We introduce IneqAgent, an agentic framework combining LLM reasoning with symbolic computation for inequality proving in Lean4. Lemma-level Monte Carlo Tree Search coordinates lemma construction, goal reformulation, and symbolic backend selection. Complementary sum-of-squares, Bernstein, and successive difference-substitution backends produce exact certificates for local Lean proof generation. The agent integrates these proofs with LLM-generated steps and uses Lean feedback to construct complete proofs checked against the original theorem statements. On four benchmarks, IneqAgent with DeepSeek-V4-Flash solves 175 of 186 problems (94.09%), achieving the highest overall success rate among the evaluated methods. Across four backbones, it achieves higher success rates at low LLM inference cost thresholds than Direct Agent using the same backbone, with lower mean inference costs over each method's successful runs. We also obtain Lean-verified strengthenings of Dittert's conjecture in dimensions four and five, and certify the Holens--Djokovic $(4,4)$ inequality, implying Merris's conjecture in dimension four.
