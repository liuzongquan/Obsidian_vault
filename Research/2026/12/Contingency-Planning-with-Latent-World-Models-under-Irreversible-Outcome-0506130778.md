---
title: "Contingency Planning with Latent World Models under Irreversible Outcomes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38195"
tags: ["CoLaP", "潜世界模型", "不可逆风险"]
---

# Contingency Planning with Latent World Models under Irreversible Outcomes

提出CoLaP，在随机且含不可逆结果的环境中用多未来采样和分支规划提升成功率。

[阅读原文](https://arxiv.org/abs/2611.38195)

## 内容

arXiv:2611.38195v1 Announce Type: new
Abstract: Latent world models plan in a compact latent space by predicting the outcomes of actions. However, these planners typically judge a plan by one deterministic rollout and its latent distance to the goal. When the environment is stochastic and some outcomes are irreversible, this fails. The rollout averages the possible outcomes and hides the risk, the distance ignores whether the goal is still reachable, and a fixed action sequence cannot react to new observations. To address this, we introduce Contingent Latent Planning (CoLaP). CoLaP keeps the world model frozen and trains from offline data without rewards. It samples several futures for each plan, scores them with a learned asymmetric time-to-goal that makes irreversible failures costly, and lets the plan branch on what the agent will observe. We evaluate CoLaP on nine stochastic navigation, reaching, and manipulation tasks, where it achieves the highest average success rate.
