---
title: "Latent Q-Barrier Shielding for Safe In-Context Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25267"
tags: ["Q-Barrier", "上下文强化学习", "安全屏蔽"]
---

# Latent Q-Barrier Shielding for Safe In-Context Reinforcement Learning

提出潜在Q-Barrier屏蔽层，无参数更新下过滤候选动作，五个安全ICRL基准代价不升。

[阅读原文](https://arxiv.org/abs/2605.25267)

## 内容

arXiv:2605.25267v2 Announce Type: replace-cross
Abstract: Safe in-context reinforcement learning (ICRL) adapts online from interaction history without test-time parameter updates while controlling episode cost under a safety budget. Under out-of-distribution (OOD) deployment shifts, pretraining-only safe ICRL can give poor reward-safety tradeoffs because the remaining budget affects behavior only through frozen policy conditioning, not an explicit action-level check against predicted future cost. We propose a latent Q-Barrier shield that learns a context representation, latent dynamics, and an ensemble cost critic before deployment. Without parameter updates, the shield infers context from history and filters or softly reweights candidate actions using the remaining budget and predicted future cost. We prove a conditional one-step barrier-margin bound over realized candidate sets, with explicit Bellman and latent-prediction error terms. Across five safe ICRL benchmarks, the shield improves deployment-time reward-safety tradeoffs over a strong safe-ICRL baseline: after a short context window, it achieves higher return in four of five benchmarks while matching or lowering average episode cost in all five. Code is available at https://github.com/kmj1122/q-barrier.
