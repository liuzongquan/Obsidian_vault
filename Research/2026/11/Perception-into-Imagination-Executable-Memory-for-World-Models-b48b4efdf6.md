---
title: "Perception into Imagination: Executable Memory for World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22294"
tags: ["可执行感知记忆", "世界模型", "Memory Maze"]
---

# Perception into Imagination: Executable Memory for World Models

提出可执行感知记忆EPM，在世界模型想象中推进显式感知状态并用于奖励与价值预测，Memory Maze 13x13上回报从23.37提升至30.37。

[阅读原文](https://arxiv.org/abs/2611.22294)

## 内容

arXiv:2611.22294v1 Announce Type: cross
Abstract: Physical agents must use what they previously saw or touched after visibility or contact is lost. Their actions change the implications of these remembered facts. We introduce executable perceptual memory (EPM), a world-model framework that advances explicit perceptual state alongside neural latent dynamics during imagination. Its evolving read-out informs reward prediction, value estimation and policy learning. We align reward inputs with the transitions that produced them and supervise the reward head on open-loop rollouts of recorded actions. On Memory Maze $13\times13$, EPM reaches 30.37 return at 1M interactions, compared with 23.37 when the same evolving read-out informs only policy and value on a common perceptual front end: a gain of 7.00 [3.80, 10.21]. The complete method also improves control on $9\times9$ and in MiniWorld. Probes of remembered, out-of-view arrivals show stronger reward anticipation in both visual implementations. Concentration, tactile recovery and real tactile frames demonstrate complementary roles of remembered facts in imagined-policy training, motion-dependent decisions and sensory-content retention. EPM connects persistent perception to the predicted consequences and learning signals of a world model for Physical AI.
