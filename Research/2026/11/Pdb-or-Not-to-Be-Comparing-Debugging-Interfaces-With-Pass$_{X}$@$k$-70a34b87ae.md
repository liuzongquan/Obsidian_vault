---
title: "Pdb or Not to Be: Comparing Debugging Interfaces With Pass$_{X}$@$k$"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08666"
tags: ["调试器Agent", "SWE-bench", "pass_X@k"]
---

# Pdb or Not to Be: Comparing Debugging Interfaces With Pass$_{X}$@$k$

论文在 SWE-bench 五百例上对比仅用调试器与仅用 bash 的编码智能体，并提出 pass_X@k 估计量，发现差异主要来自运行波动而非工具互补。

[阅读原文](https://arxiv.org/abs/2611.08666)

## 内容

arXiv:2611.08666v1 Announce Type: new
Abstract: Interactive debuggers are indispensable to human software development, yet coding agents overwhelmingly rely on edit-execute-observe loops, using common bash tools, test scripts, and print statements to debug via repeated shell commands. Stepping through a debugger provides live access to runtime state, which may enable different problem-solving capabilities. However, prior work typically introduces the debugger as an additional tool or through a new subagent, making its individual contribution difficult to isolate from the associated scaffold changes. To address this, we compare a debugger-only agent against a bash-only agent on all 500 SWE-bench Verified instances, holding the rest of the scaffold fixed. We evaluate both architectures on two models, GPT-OSS-120B and Nemotron-3-Ultra-550B, with three independent runs per architecture $\times$ model configuration. Crucially, to distinguish interface specialization from expanded coverage under repeated sampling, we introduce pass$\_X$@$k$, a cross-agent pass@$k$ that provides an unbiased estimator of the probability that at least one of $k$ agents is successful. Although the bash and debugger agents solve partially disjoint subsets of the benchmark in any single pair of runs, our pass$\_X$@$2$ estimator reveals that this is largely due to run-to-run variance rather than tool complementarity. Across both models, we find that two bash rollouts outperform the combination of one bash and one debugger rollout. Our findings highlight the importance of accounting for stochastic variance in evaluating agent and tool diversity, and we hope that pass$\_X$@$k$ will serve as a useful framework for the community.
