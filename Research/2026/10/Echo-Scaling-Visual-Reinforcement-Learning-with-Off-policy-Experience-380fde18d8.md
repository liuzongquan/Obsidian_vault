---
title: "Echo: Scaling Visual Reinforcement Learning with Off-policy Experience"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37865"
tags: ["Echo", "视觉强化学习", "逆蒸馏"]
---

# Echo: Scaling Visual Reinforcement Learning with Off-policy Experience

提出单阶段off-policy视觉RL框架Echo，用状态策略逆蒸馏采集无渲染经验，参考回报耗时平均降低60%。

[阅读原文](https://arxiv.org/abs/2610.37865)

## 内容

arXiv:2610.37865v1 Announce Type: cross
Abstract: Scaling visual reinforcement learning (RL) with GPU-accelerated simulation is computationally expensive due to rendering and visual-policy inference costs. Consequently, two-stage teacher--student distillation is commonly used to train visual policies, but introduces an imitation gap. In this preliminary study, we introduce \echomethod{}, \textbf{a single-stage off-policy RL framework that scales experience collection without proportionally increasing visual computation}. Through \textbf{inverse distillation}, a state-based auxiliary policy imitates the evolving visual policy and collects inexpensive, unrendered experience. Echo leverages this experience for off-policy value learning, directly improving the visual policy through a shared privileged critic. We instantiate \echomethod{} with FastTD3 and evaluate it on three visual control tasks and two dexterous manipulation tasks in Genesis. Relative to \sdpgmethod{} under the evaluated configurations, Echo reduces time to reference returns by an average of \textbf{60\% across the three locomotion tasks} and \textbf{56\% across both hand tasks}, while improving peak mean returns by \textbf{62\% and 12\%}, respectively. Both hand tasks also achieve higher mean returns at matched simulator-transition budgets. These initial results suggest that scaling off-policy experience is a promising approach to efficient direct visual RL.
