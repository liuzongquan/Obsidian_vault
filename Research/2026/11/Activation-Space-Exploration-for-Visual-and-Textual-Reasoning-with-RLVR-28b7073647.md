---
title: "Activation-Space Exploration for Visual and Textual Reasoning with RLVR"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27012"
tags: ["ASE", "RLVR", "激活空间探索"]
---

# Activation-Space Exploration for Visual and Textual Reasoning with RLVR

提出激活空间探索ASE，按正误响应激活差聚类生成探索向量，Qwen3-VL-2B提升5.41分。

[阅读原文](https://arxiv.org/abs/2610.27012)

## 内容

arXiv:2610.27012v2 Announce Type: replace-cross
Abstract: Reinforcement learning with verifiable rewards (RLVR) improves visual and textual reasoning by sampling responses, scoring them with an automatic verifier, and updating the policy from the resulting rewards. The policy therefore receives direct learning signals only from trajectories that appear in its rollouts. Yet repeated sampling from the same policy can concentrate on similar reasoning paths, leaving useful alternatives unexplored under a fixed rollout budget. We introduce Activation-Space Exploration (ASE), an online method for diversifying training rollouts. By clustering activation differences between correct and incorrect responses to the same problem, ASE builds a structured bank of latent exploration vectors. Different vectors are then applied to subsequent rollouts to explore alternative reasoning paths. Under the same rollout budget, ASE improves average accuracy over GRPO on Qwen3-VL-2B-Instruct by 5.41 and 3.15 percentage points across six visual mathematical and six general visual reasoning benchmarks, respectively. On Qwen3-1.7B-Base, it improves average Mean@8 over GRPO across six mathematical reasoning benchmarks by 4.87 percentage points, with gains also observed on Qwen3-8B-Base.
