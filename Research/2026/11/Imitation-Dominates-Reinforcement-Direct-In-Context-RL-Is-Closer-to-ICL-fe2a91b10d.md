---
title: "Imitation Dominates Reinforcement: Direct In-Context RL Is Closer to ICL Than RL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11152"
tags: ["直接ICRL", "上下文学习", "奖励信号"]
---

# Imitation Dominates Reinforcement: Direct In-Context RL Is Closer to ICL Than RL

控制实验显示直接上下文RL中奖励影响很小，行为更接近上下文学习而非强化学习。

[阅读原文](https://arxiv.org/abs/2610.11152)

## 内容

arXiv:2610.11152v4 Announce Type: replace-cross
Abstract: LLM agents increasingly improve at inference time by accumulating experience in context rather than by updating parameters. This process is often described as in-context reinforcement learning (ICRL). Whether in-context learning (ICL) can actually play the role of RL, however, has not been tested. We study this question in its simplest form, direct ICRL, where the model conditions directly on raw trajectory-reward pairs, and ask whether the reward acts as a learning signal. Through controlled experiments on four benchmarks across six models, we find that the reward is read, but its effect is small: flipping, randomizing, or removing the reward leaves the improvement curve almost unchanged, and this holds even under meta-prompts that explicitly instruct the model to explore, exploit, or reason over rewards. Trajectories drive improvement, but not through their semantic content: shuffled or corrupted trajectories work as well as real ones. These patterns closely mirror those known in ICL, suggesting that direct ICRL is better understood as a special case of ICL than as inference-time RL. This reframing has implications for agent memory design: ICL factors such as input distribution and demonstrations may matter more than RL elements such as reward shaping and exploration.
