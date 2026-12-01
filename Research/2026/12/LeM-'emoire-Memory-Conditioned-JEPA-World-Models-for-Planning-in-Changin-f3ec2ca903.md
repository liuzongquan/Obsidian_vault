---
title: "LeM\\'emoire: Memory-Conditioned JEPA World Models for Planning in Changing Worlds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38780"
tags: ["LeMémoire", "JEPA", "世界模型"]
---

# LeM\'emoire: Memory-Conditioned JEPA World Models for Planning in Changing Worlds

提出LeMémoire，用跨回合存储的转移记忆推断动力学码，在动力学偏移下将PushT超范围成功率从50%提至72%。

[阅读原文](https://arxiv.org/abs/2611.38780)

## 内容

arXiv:2611.38780v1 Announce Type: cross
Abstract: JEPA world models plan by predicting the consequences of actions in a learned latent space. However, the dynamics of an environment often depend on factors the agent cannot observe, such as friction or the response of its actuators. Because these models predict from only a few recent frames, they cannot distinguish environments that differ only in these factors, and their plans degrade under dynamics shifts. We propose LeM\'emoire, a JEPA world model that plans by conditioning its predictor on a memory of every transition it has executed in its current world, kept across episodes. As the agent acts, the memory stores each action together with the outcome it produced. From these transitions the model reads a dynamics code, which conditions its predictions of the effects of its next actions. At test time, the model adapts by writing its transitions into its memory, without accessing the hidden factors or changing any weight. In three environments, memory raises planning success under dynamics shifts outside the training range above that of the same model trained on the same data without memory. On PushT, it raises out-of-range success from 50% to 72% and success under unseen dynamics by 18 points, and it significantly outperforms test-time training out of range and under combined shifts in 11 of 12 paired comparisons across environments and backbones. A history encoder limited to the current episode recovers less than half of the gain, so the gain comes from the experience kept across episodes. A JEPA world model can thus adapt to dynamics shifts from a memory of its own transitions.
