---
title: "Not Every User Says It All: Training Tool-Using Agents Beyond Ideal Simulated Users"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24294"
tags: ["StaGPO", "弱用户", "工具Agent"]
---

# Not Every User Says It All: Training Tool-Using Agents Beyond Ideal Simulated Users

构造表达不完整的弱用户场景并训练工具Agent，提出StaGPO使Qwen3.5-2B弱用户成功率升至76.8%，高于GRPO 4.8点。

[阅读原文](https://arxiv.org/abs/2610.24294)

## 内容

arXiv:2610.24294v1 Announce Type: cross
Abstract: Tool-using agents are trained and evaluated almost exclusively with strong simulated users who state every detail clearly, yet real users are often weaker. We construct weak users by masking sentences of a simulated user's replies, holding the task and the user's knowledge fixed, and cross-evaluate agents trained with strong and weak users on tau2-bench and ToolWOZ. Weak users lower the success of every policy, and training with them does not help: no policy trained with weak users, through fixed masks, mixtures or a curriculum, serves weak users better than the strong-trained policy beyond run-to-run noise, and prompting the agent to ask more does not help either. We propose StaGPO (State-Grouped Policy Optimization): the agent writes what the task needs, what is missing and how it is being filled, and GRPO uses this state to compare turns of different rollouts that reach the same situation, assigning step-level credit. Within the standard recipe of a small SFT cold start followed by RL, StaGPO makes weak-user training useful: on ToolWOZ, the Qwen3.5-2B policy trained with weak users reaches 76.8% with weak users, the highest of any Qwen3.5-2B policy we trained, 4.8 points above GRPO and 2.8 above the strongest baseline; it is also 5.4 points above GRPO with strong users, and generalises to an unseen mask rate; trained with strong users instead, it serves weak users at least as well as GRPO trained with weak users. On tau2-bench it scores highest with weak users for both models, by a small margin for Qwen3.5-4B.
