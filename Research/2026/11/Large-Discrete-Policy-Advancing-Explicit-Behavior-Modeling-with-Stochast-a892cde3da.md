---
title: "Large Discrete Policy: Advancing Explicit Behavior Modeling with Stochastic Iterative Scoring"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.07049"
tags: ["LDiP", "离散策略", "迭代评分"]
---

# Large Discrete Policy: Advancing Explicit Behavior Modeling with Stochastic Iterative Scoring

提出LDiP完全离散行为建模框架，用随机迭代评分提升策略可解释性与表现。

[阅读原文](https://arxiv.org/abs/2609.07049)

## 内容

arXiv:2609.07049v2 Announce Type: replace-cross
Abstract: Behavior policies are often formulated as continuous generative models, whose iterative denoising processes are expressive but difficult to interpret and prone to producing implausible actions. We propose the Large Discrete Policy (LDiP), a fully discrete behavior modeling framework that selects actions from a large vocabulary of physically plausible candidates. Rather than perturbing actions, LDiP improves expressivity through stochastic iterative scoring: it progressively re-scores and prunes candidates with score-space stochasticity, enabling fine-grained ranking and exploration among plausible actions while preserving an explicit decision process. Across end-to-end planning, closed-loop driving, robotic manipulation, and vision-language-action settings, LDiP consistently outperforms strong discrete and continuous baselines in autonomous driving, and exceeds or matches continuous generative policies in robotic manipulation. These results show that discrete policies, when equipped with effective scoring mechanisms, offer an expressive, plausible, and interpretable alternative for behavior modeling. Project website: https://zhenxinli.net/LargeDiscretePolicy/.
