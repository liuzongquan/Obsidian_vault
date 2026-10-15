---
title: "Auditing LLM Program Search for Bermudan Stopping with Primal--Dual Certificates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14063"
tags: ["Bermudan期权", "原始-对偶证书", "LLM程序搜索"]
---

# Auditing LLM Program Search for Bermudan Stopping with Primal--Dual Certificates

用蒙特卡洛估计下界与对偶上界审计LLM程序搜索生成的Bermudan期权策略，发现无选中程序稳定优于Ridge LSMC，并指出搜索是否有效取决于报告规则。

[阅读原文](https://arxiv.org/abs/2610.14063)

## 内容

arXiv:2610.14063v1 Announce Type: cross
Abstract: LLM program-search agents are usually judged by the score that drives their search. We study LLM-driven search over Python exercise policies for Bermudan options, an optimal stopping problem where a trusted evaluator owns the simulation and a dual upper bound~$U$. For any policy, $0 \le V^\star - L\_\pi \le U - L\_\pi$; we report Monte Carlo estimates of both bounds with their sampling error. We audit 24 generation attempts from two pipelines, a six-pair feedback-representation ablation, and a holdout evaluated after selection was frozen. No selected generated program improves on Ridge LSMC consistently or by more than Monte Carlo uncertainty; holdout gap scores lie within $0.002$ of it. On six one-dimensional puts, a high-precision binomial reference places Ridge within Monte Carlo noise of optimal and attributes 99\% of the estimated gap to dual-bound looseness, so this dual audits validity but cannot certify progress at the search's scale. Structured memory showed no benefit over score-only memory in this ablation. Whether search ``worked'' depends on reporting rules: retaining the initial reference, freezing selection before holdout, and counting failures.
