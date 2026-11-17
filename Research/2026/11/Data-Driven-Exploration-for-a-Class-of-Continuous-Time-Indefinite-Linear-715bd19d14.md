---
title: "Data-Driven Exploration for a Class of Continuous-Time Indefinite Linear--Quadratic Reinforcement Learning Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 69
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.00358"
tags: ["LQ控制", "自适应探索", "无模型RL"]
---

# Data-Driven Exploration for a Class of Continuous-Time Indefinite Linear--Quadratic Reinforcement Learning Problems

针对不定线性二次控制提出自适应熵与策略方差探索，取得与最佳无模型结果同阶的次线性遗憾。

[阅读原文](https://arxiv.org/abs/2507.00358)

## 内容

arXiv:2507.00358v3 Announce Type: replace-cross
Abstract: We study reinforcement learning (RL) for a class of continuous-time stochastic linear-quadratic (LQ) control problems, where volatilities depend on both states and controls while states are scalar-valued and there are no running control rewards, the last feature also leading to the so-called indefinite LQ controls. We propose a model-free, data-driven exploration mechanism that adaptively adjusts entropy regularization by the critic and policy variance by the actor. Unlike the constant or deterministic exploration schedules employed in the existing literature, which require extensive tuning for implementations and ignore learning progress during iterations, our adaptive exploratory approach boosts learning efficiency with minimal tuning. Despite its flexibility, our method achieves a sublinear regret bound that matches the best-known model-free results for this class of LQ problems, which were previously derived only with fixed exploration schedules. Numerical experiments demonstrate that adaptive explorations accelerate convergence and improve regret performance compared to the non-adaptive model-free and model-based counterparts.
