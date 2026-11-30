---
title: "Learning to Persist in Visual Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36436"
tags: ["持续探索", "视觉搜索", "强化学习"]
---

# Learning to Persist in Visual Search

提出Persistent Exploration强化学习方法，让模型失败后继续搜索，将VisualProbe难题准确率从50%提至66%。

[阅读原文](https://arxiv.org/abs/2611.36436)

## 内容

arXiv:2611.36436v1 Announce Type: new
Abstract: When learning to search for target objects in cluttered environments, vision-language models trained with standard reinforcement learning often make progress on easy problems but plateau on harder ones. We find that this plateau is due to models giving up or stopping prematurely after failed exploration, resulting in rollouts with no learning signal. We propose Persistent Exploration, a reinforcement learning method which guides models to continue exploring after unsuccessful attempts, using prior context to inform subsequent exploration. We update the policy to learn from the failed and recovered attempts, and to evaluate when further exploration is needed at test time. On a suite of challenging visual search tasks, encouraging persistent exploration leads to significant gains over standard reinforcement learning and methods that allocate additional independent rollouts to hard tasks. Persistent exploration training improves accuracy on hard VisualProbe problems from 50.0% to 66.0% over standard RL, and outperforms open general reasoners and specialized visual search models of similar size. Our trained models recover more often from failure and are less likely to give confident but incorrect answers prematurely. Our results demonstrate that persistence after failure is itself a powerful learning signal.
