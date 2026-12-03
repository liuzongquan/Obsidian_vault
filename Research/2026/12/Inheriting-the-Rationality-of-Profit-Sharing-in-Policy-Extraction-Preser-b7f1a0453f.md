---
title: "Inheriting the Rationality of Profit Sharing in Policy Extraction: Preservation Conditions and Implications for Geometrically Decaying Credit Assignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03490"
tags: ["收益分享", "策略提取", "信用分配"]
---

# Inheriting the Rationality of Profit Sharing in Policy Extraction: Preservation Conditions and Implications for Geometrically Decaying Credit Assignment

推广收益分享理性定理，给出策略提取保持理性的条件和几何衰减信用分配结果。

[阅读原文](https://arxiv.org/abs/2612.03490)

## 内容

arXiv:2612.03490v1 Announce Type: cross
Abstract: This paper generalizes the scope of the Rationality Theorem of Profit Sharing (PS) by separating credit assignment from policy extraction. We define policy extraction methods that preserve the set of maximum-credit rules as the set of maximum-probability rules at every known sensory input, and show that, under the assumptions of the original theorem, such methods inherit Local Rationality and Global Rationality, including the necessity and sufficiency of the original rationality condition. Methods that preserve the strict order of credits in the selection probabilities form an important subclass. We present proportional selection, softmax selection, and weighted maximum likelihood estimation as examples of this subclass, and greedy and $\varepsilon$-greedy selection with uniform tie-breaking as maximum-rule-set-preserving methods that are not necessarily strictly credit-order preserving. We derive sufficient conditions for preserving rationality under function approximation. For the geometrically decaying reinforcement function $f\_j = f\_0\gamma^j$, we confirm that the original rationality condition holds for every finite episode length if and only if $\gamma \leq 1/(L+1)$. We give a counterexample with $\gamma = 0.99$ for nonnegative credit assignment and discuss implications for recent language models. We also show that proportional selection is invariant to a common scaling of credits, whereas the probability gap of softmax selection with a fixed temperature shrinks.
