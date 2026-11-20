---
title: "RL Can Only Reinforce What It Sees Succeed"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26084"
tags: ["强化学习", "GRPO", "稀有成功信号"]
---

# RL Can Only Reinforce What It Sees Succeed

在贝叶斯玩家博弈环境中发现RL只能强化已见成功，约35个成功尝试组给出学习成功与否的临界预测。

[阅读原文](https://arxiv.org/abs/2611.26084)

## 内容

arXiv:2611.26084v1 Announce Type: cross
Abstract: When a familiar rule stops working, an agent has to weigh what pre-training taught it against what it now observes. We ask how outcome-reward reinforcement learning (RL) changes this balance, in a puzzle world where both sides are known: small language models trained from scratch on games played by a Bayesian player, so that the prior and the right answer are exact. Base models hedge as their corpus did, and RL turns that hedging into decisions, in whichever direction the reward favours. But RL can only reinforce what it sees succeed. When the right action is rare, each run either learns it everywhere or not at all, and which runs take off is predicted before training by one count: the expected number of groups of attempts in which the action wins. About 35 such groups give even odds. The count holds for new and repeated problems and for groups of 4 to 256 attempts, and across learning rates, optimizers, GRPO variants and model sizes from 1.3M to 85M parameters, which move the threshold but not what is counted.
