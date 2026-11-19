---
title: "Swiss-Knife: A Framework for Reconfigurable Externalised Multi-Objective Alignment at Decode Time"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.22226"
tags: ["Swiss-Knife", "解码时对齐", "多目标"]
---

# Swiss-Knife: A Framework for Reconfigurable Externalised Multi-Objective Alignment at Decode Time

Swiss-Knife把对齐规范做成运行时对象，证明成对聚合算子表示定理与稳定性，在六个解码时方法中取得最佳平衡前沿。

[阅读原文](https://arxiv.org/abs/2609.22226)

## 内容

arXiv:2609.22226v2 Announce Type: replace
Abstract: Decode-time alignment methods steer a frozen language model by scoring candidate continuations with an external reward and selecting the maximiser. We argue that this shared design is a single degenerate point in a much larger space. We introduce Swiss-Knife, a framework for externalised multi-objective alignment in which the alignment specification is a first-class runtime object: hot-swappable scoring blades, a batch normaliser, a pairwise aggregation operator, and a selection rule. Six axioms characterise the admissible aggregation operators, and we prove a representation theorem: every operator satisfying them has the form $R\_i = \sum\_{j \neq i} g((\mu\_i - \mu\_j)/s(\sigma\_i,\sigma\_j))$, a two-parameter family containing probit and logistic comparison rules and pointwise argmax as named coordinates. Within it, pairwise aggregation is Lipschitz-stable under adversarial reward contamination while argmax is not, and Candidate-Batch Normalization (CBN) makes the weight simplex invariant to the rescalings under which reward models are only ever identified. Our reference instantiation pairs DPO-LoRA blades with an uncertainty-aware pairwise tournament. Sweeping the helpfulness/honesty/harmlessness simplex, it attains the best balanced frontier of six decode-time methods (harmonic $F\_1$ 0.797 vs. 0.750 for the strongest baseline, $p < 10^{-14}$) with the lowest refusal rate and highest helpfulness of any arm, and reconfigures its objectives in 0.05 ms with no gradient computation. Ablating CBN costs 0.217 $F\_1$, and the metadata confirms the predicted mechanism: the lowest-variance blade retains 9% of its nominal 33% influence, and the collapse follows the predicted ordering.
