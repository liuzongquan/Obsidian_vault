---
title: "Exploration via Activation-Space Steering for Reinforcement Learning with Verifiable Rewards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27012"
tags: ["ASE", "激活空间", "RLVR"]
---

# Exploration via Activation-Space Steering for Reinforcement Learning with Verifiable Rewards

提出激活空间探索ASE，用正确与错误响应的激活差异构造探索向量，数学推理平均提升。

[阅读原文](https://arxiv.org/abs/2610.27012)

## 内容

arXiv:2610.27012v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards (RLVR) trains a language model by sampling responses, scoring them with an automatic verifier, and updating the policy from the resulting rewards. The policy therefore receives direct learning signals only from trajectories that appear in its rollouts. Yet repeated sampling from the same policy can concentrate on similar reasoning paths, leaving useful alternatives unexplored under a fixed rollout budget. We introduce Activation-Space Exploration (ASE), an online method for diversifying training rollouts. By clustering activation differences between correct and incorrect responses to the same problem, ASE builds a structured bank of latent exploration vectors. Different vectors are then applied to subsequent rollouts to explore alternative reasoning paths. On Qwen3-1.7B-Base and Qwen3-8B-Base trained on DAPO-Math-17k, ASE improves average Mean@8 across six mathematical reasoning benchmarks over GRPO by 4.87 and 1.87 percentage points, respectively, under the same rollout budget.
