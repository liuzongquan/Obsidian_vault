---
title: "Stochastic Pruning of the DPO Computation Graph: 1.4x Faster Training and Lower Peak Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29538"
tags: ["DPO剪枝", "1.4倍加速", "显存降低"]
---

# Stochastic Pruning of the DPO Computation Graph: 1.4x Faster Training and Lower Peak Memory

提出DPO计算图随机剪枝统一框架，分支剪枝带来1.426倍单步加速、约30%训练时间节省，精度略有下降。

[阅读原文](https://arxiv.org/abs/2610.29538)

## 内容

arXiv:2610.29538v1 Announce Type: cross
Abstract: Direct preference optimization (DPO) incurs training costs in output scoring, sequence execution, and backpropagation, so reducing supervision alone does not necessarily save computation. We introduce a unified framework for stochastic pruning of the DPO computation graph that independently samples response positions for scoring, response prefixes for execution, and preference branches for backpropagation. By making these selections before the corresponding operations, the framework omits computation at each stage of a training step. Our analysis characterizes the objective changes induced by position and sequence pruning and uses inverse-probability weighting to obtain a conditionally unbiased single-branch gradient estimator for the sampled objective. Controlled measurements show that position and sequence pruning primarily reduce peak memory, with most output-memory savings attributable to an implementation that retains full response supervision. Branch pruning yields a $1.426\times$ step-time speedup over a concatenated DPO baseline and reduces training time by about 30\% relative to stock DPO across two model families, with slightly lower mean accuracy and benchmark-dependent changes in open-ended scores. These findings relate the resource benefits of stochastic graph pruning to the computation omitted and the resulting changes in the training objective.
