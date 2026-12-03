---
title: "Do World Models Learn Global Understanding?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34058"
tags: ["世界模型", "组合训练", "约束传播"]
---

# Do World Models Learn Global Understanding?

在幺半群任务上发现下一状态训练无法传播全局约束，组合训练达96%，4B-14B LLM上81%对0%。

[阅读原文](https://arxiv.org/abs/2609.34058)

## 内容

arXiv:2609.34058v2 Announce Type: replace-cross
Abstract: AI systems often feel brittle and fragmented. An LLM may correctly explain a concept but fail to apply it, or follow safety instructions in one context but not another. This suggests a failure to lift local information to global understanding. We frame "understanding" as learning constraints and propagating their consequences. We build learning tasks on monoid worlds, sets of states connected by action transitions, where observed transitions and an unseen constraint jointly determine held-out transitions, so generalization tests whether models infer and propagate global constraints from local transitions. Across attention, recurrent, and state-space architectures, next-state training on observed paths fits the data but fails to propagate non-trivial constraints. Compositional training, which uses identical paths but hides intermediate states, propagates inverse, commutative, and composition constraints at 96% accuracy against under 1% for next-state training. A linear analysis shows how the compositional objective incentivizes a shared, constraint-propagating state representation. Gains hold at scale and in realistic domains: 174M-parameter world models of scanned homes propagate geometric constraints at 66% against 13%, and 4B-14B LLMs finetuned on naturalistic articles propagate composition constraints at 81% against 0%. For control by search, imagination, or representation, compositionally trained world models reach goals optimally via held-out transitions 78% of the time, against 13%. To measure how far constraints propagate, we define proof depth, the fewest inference rounds needed to derive a held-out transition. Accuracy falls from 95% at depth one to 49% at depth two, but longer training paths improve deeper propagation. These results formalize the study of global understanding and show that compositional training promotes information propagation and integration.
