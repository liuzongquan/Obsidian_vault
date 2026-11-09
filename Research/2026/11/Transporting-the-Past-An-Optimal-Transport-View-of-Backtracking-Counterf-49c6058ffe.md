---
title: "Transporting the Past: An Optimal Transport View of Backtracking Counterfactuals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08682"
tags: ["最优传输", "反事实推断", "因果"]
---

# Transporting the Past: An Optimal Transport View of Backtracking Counterfactuals

论文从最优传输视角研究结构因果模型的反事实推断，提出两种传输框架并在非双射 SCM 合成实验上分析代价与约束满足的权衡。

[阅读原文](https://arxiv.org/abs/2611.08682)

## 内容

arXiv:2611.08682v1 Announce Type: new
Abstract: We study backtracking counterfactual inference for Structural Causal Models (SCMs) through the lens of optimal transport. In SCMs, a factual observation generally induces a posterior distribution over exogenous variables, making counterfactual inference inherently distributional. We introduce two complementary frameworks that transport this posterior onto the set of exogenous configurations satisfying a desired counterfactual query. The first constructs a natural pointwise projection and is suitable when the transported exogenous distribution can be used directly. The second enforces mutual independence among counterfactual exogenous variables, so that the transported variables remain interpretable as genuine exogenous noises of the same SCM. We show that both frameworks are consistent with the original backtracking counterfactual principle, and we propose marginal, penalty-based, and hard-constrained solvers for finite-posterior settings. Synthetic experiments on non-bijective SCMs illustrate the geometry of the problem and reveal trade-offs among transport cost, counterfactual constraint satisfaction, and preservation of exogenous independence.
