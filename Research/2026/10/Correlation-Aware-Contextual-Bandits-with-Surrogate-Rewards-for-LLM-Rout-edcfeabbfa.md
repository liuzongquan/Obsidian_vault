---
title: "Correlation-Aware Contextual Bandits with Surrogate Rewards for LLM Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.09015"
tags: ["上下文赌博机", "LLM路由", "代理奖励"]
---

# Correlation-Aware Contextual Bandits with Surrogate Rewards for LLM Routing

研究带代理奖励的相关臂上下文赌博机用于LLM路由，给出两种设计的遗憾界并在路由基准上验证精度成本权衡。

[阅读原文](https://arxiv.org/abs/2607.09015)

## 内容

arXiv:2607.09015v2 Announce Type: replace-cross
Abstract: We study contextual bandit problems with correlated arms and access to surrogate reward signals produced by a machine learning model, motivated by applications such as large language model (LLM) routing. Unlike classical contextual bandits that rely solely on bandit feedback and assume conditional independence across arms, our setting allows context-dependent inter-arm correlations and auxiliary reward information that may be noisy or misspecified. We propose algorithms that leverage such surrogate rewards through two complementary designs. A coupled reward-mixing approach pools true and surrogate rewards to accelerate learning when surrogate signals are reliable, while a decoupled prediction-mixing approach maintains separate estimators for bandit feedback and surrogate rewards and adaptively combines their predictions. This decoupling yields robustness to surrogate misspecification, recovering regret guarantees comparable to reward-only bandit methods in the worst case, while achieving improved regret when surrogate predictions are sufficiently informative. We provide theoretical regret analyses for both approaches and evaluate them on LLM routing benchmarks under varying accuracy versus cost trade-offs. The results demonstrate improved sample efficiency and consistently better accuracy-cost trade-offs compared to standard contextual bandit baselines and strong static routing methods.
