---
title: "Q-MMR: Off-Policy Evaluation via Recursive Reweighting and Moment Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.06474"
tags: ["Q-MMR", "离策略评估", "矩匹配"]
---

# Q-MMR: Off-Policy Evaluation via Recursive Reweighting and Moment Matching

提出Q-MMR离策略评估框架，通过递归重加权与矩匹配学习数据点权重，并给出维度无关的有限样本保证。

[阅读原文](https://arxiv.org/abs/2605.06474)

## 内容

arXiv:2605.06474v3 Announce Type: replace-cross
Abstract: We present a novel theoretical framework, Q-MMR, for off-policy evaluation in finite-horizon MDPs. Q-MMR learns a set of scalar weights, one for each data point, such that the reweighted rewards approximate the expected return under the target policy. The weights are learned inductively in a top-down manner via a moment matching objective against a value-function discriminator class. Notably, and perhaps surprisingly, a data-dependent finite-sample guarantee for general function approximation can be established under only the realizability of $Q^\pi$, with a dimension-free bound -- that is, the error does not depend on the statistical complexity of the function class. We also establish connections to several existing methods, such as importance sampling and linear FQE. Further theoretical analyses shed new light on the nature of coverage, a concept of fundamental importance to offline RL.
