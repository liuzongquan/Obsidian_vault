---
title: "Human-like autonomy emerges from self-play and a pinch of human data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.19370"
tags: ["自博弈", "驾驶策略", "人类数据"]
---

# Human-like autonomy emerges from self-play and a pinch of human data

以30分钟人类示范作为正则项结合自博弈，训练出与人兼容的驾驶策略，单张消费级GPU15小时完成。

[阅读原文](https://arxiv.org/abs/2606.19370)

## 内容

arXiv:2606.19370v2 Announce Type: replace-cross
Abstract: Self-play reinforcement learning has recently emerged as a way to train driving policies without any human data. It uses cheap, large-scale simulations to substitute expensive, large-scale human driving demonstrations. A key limitation of this approach is that policies trained through pure self-play can learn effective but alien driving conventions incompatible with people. Previous works attempt to mitigate such behavioral misalignments through extensive reward engineering and domain randomization, which are brittle and labor-intensive. Instead of completely discarding human demonstrations, our method treats them as a regularization objective on top of a minimal safe goal-reaching reward. Like the spice in a good stew, we find that a little human data goes a long way: our method uses only 30 minutes of human demonstrations, 2500x fewer than comparable imitation learning approaches. Resulting policies coordinate with held-out human trajectories and complete training in 15 hours on a single consumer-grade GPU. Videos and full source code are available at https://spiced-self-play.com/.
