---
title: "Do LLMs Learn from Rewards in Context? : Rethinking the role of reward in In-Context RL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11152"
tags: ["In-Context RL", "奖励信号", "LLM智能体"]
---

# Do LLMs Learn from Rewards in Context? : Rethinking the role of reward in In-Context RL

在四个基准六个模型上检验直接上下文强化学习，发现翻转、随机化或移除奖励几乎不改变改进曲线，且内容被破坏的轨迹同样有效，说明其更接近上下文学习。

[阅读原文](https://arxiv.org/abs/2610.11152)

## 内容

arXiv:2610.11152v3 Announce Type: replace-cross
Abstract: LLM agents increasingly improve at inference time by accumulating experience in context rather than by updating parameters. This process is often described as in-context reinforcement learning (ICRL). Whether in-context learning (ICL) can actually play the role of RL, however, has not been tested. We study this question in its simplest form, direct ICRL, where the model conditions directly on raw trajectory-reward pairs, and ask whether the reward acts as a learning signal. Through controlled experiments on four benchmarks across six models, we find that the reward is read, but its effect is small: flipping, randomizing, or removing the reward leaves the improvement curve almost unchanged, and this holds even under meta-prompts that explicitly instruct the model to explore, exploit, or reason over rewards. Trajectories drive improvement, but not through their semantic content: shuffled or corrupted trajectories work as well as real ones. These patterns closely mirror those known in ICL, suggesting that direct ICRL is better understood as a special case of ICL than as inference-time RL. This reframing has implications for agent memory design: ICL factors such as input distribution and demonstrations may matter more than RL elements such as reward shaping and exploration.
