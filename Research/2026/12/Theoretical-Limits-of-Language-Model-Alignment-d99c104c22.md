---
title: "Theoretical Limits of Language Model Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07105"
tags: ["KL预算", "对齐上限", "奖励集成"]
---

# Theoretical Limits of Language Model Alignment

推导KL预算下奖励提升上限的闭式解，证明奖励集成可缓解reward hacking，best-of-N接近理论上限。

[阅读原文](https://arxiv.org/abs/2605.07105)

## 内容

arXiv:2605.07105v2 Announce Type: replace-cross
Abstract: Language model (LM) alignment improves model outputs to reflect human preferences while preserving the capabilities of the base model. The most common alignment approaches are (i) reinforcement learning, which maximizes the expected reward under a KL divergence constraint, and (ii) best-of-$N$ alignment, which selects the highest-reward output among $N$ candidates. Despite their widespread use, the fundamental limits of reward improvement under a KL budget remain poorly understood. We characterize the limits of LM alignment by deriving the maximum achievable reward gain for a fixed KL budget. Our first result provides a closed-form expression for the optimal reward improvement, governed by a Jeffreys divergence term rather than the $\sqrt{\texttt{KL}}$ used in prior analyses. We reformulate this expression as a covariance under the base model, yielding a practical estimator that predicts achievable alignment gains from base model samples alone. We extend our analysis to the proxy reward setting, showing that the gap between ideal and proxy alignment (reward hacking) grows exponentially with the magnitude of reward error and the inverse of the KL penalty. We then prove that reward ensembling mitigates reward hacking, providing a theoretical justification for this technique used in practice. Empirically, we compute the KL-reward Pareto frontier for two alignment tasks for LMs, safety and summarization, and show that best-of-$N$ closely approaches the theoretical limit, while PPO, GRPO, and DPO remain substantially suboptimal. Our theoretical results shed light on several empirically observed phenomena in the alignment literature and suggest that algorithmic improvements are needed to achieve optimal alignment without high inference costs.
