---
title: "Conservative Dueling Bandits: Preference Learning under Baseline Constraints"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36708"
tags: ["保守赌博机", "偏好学习", "MaxInP-BC"]
---

# Conservative Dueling Bandits: Preference Learning under Baseline Constraints

研究带基线约束的保守上下文dueling bandits，提出MaxInP-BC与BTIGW-BC，在保证累计安全的同时获得次线性遗憾。

[阅读原文](https://arxiv.org/abs/2610.36708)

## 内容

arXiv:2610.36708v1 Announce Type: cross
Abstract: Contextual dueling bandits learn from pairwise comparisons, the same feedback used to fine-tune language models from human preferences. Standard algorithms explore aggressively and can show users two poor options. We study conservative contextual dueling bandits, which require that, at every round, the cumulative score of the better displayed item stay above a $(1-\alpha)$ fraction of a trusted baseline's. An item's score is its probability of beating the best available item, so the constraint depends only on utility differences and needs no absolute rewards. This also changes how safety can be certified: we show that transferring the safety test of the conservative bandit algorithm CLUCB unchanged can incur linear regret, even when the baseline's utilities are known exactly. For linear utilities, we develop MaxInP-BC, which certifies scores through utility gaps and, when it must fall back, pairs the baseline with an informative partner so that fallback rounds still drive learning. It is safe with high probability at all times, with regret $\tilde{O}(d\sqrt{T}/\kappa)$ plus an additive cost of conservatism that does not grow with the horizon. For general utility classes, we develop BTIGW-BC, which turns the guarantee of an online logistic-regression oracle into cumulative safety certificates. It is safe at all times, makes finitely many fallbacks, and has sublinear regret whenever the oracle's logistic regret is sublinear. In experiments, both satisfy the constraint, which their unconstrained counterparts often violate, at a moderate cost in regret.
