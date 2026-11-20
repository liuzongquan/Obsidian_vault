---
title: "Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26420"
tags: ["Awaken-HI", "人形机器人", "全身运动"]
---

# Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience

构建Awaken-Human全身人类经验数据并训练Awaken-HI，人形机器人八任务平均成功率93.75%。

[阅读原文](https://arxiv.org/abs/2611.26420)

## 内容

arXiv:2611.26420v1 Announce Type: cross
Abstract: A central goal of humanoid robotics is for robots to perform the everyday work people do in homes and workplaces. Existing egocentric video datasets cover many of these activities but provide little synchronized whole-body motion data for learning loco-manipulation at scale. We build Awaken-Human, which pairs approximately 50,000 hours of egocentric stereo video with synchronized whole-body human motion and covers more than 100 skills. Building on this, we also introduce Awaken-HI (Humanoid Intelligence), a vision-language-action model for humanoid loco-manipulation that jointly predicts original human motion and retargeted robot actions through a shared action expert. We show that loco-manipulation skills transfer more effectively from people to humanoids when human trajectories directly supervise the shared action expert. Increasing human pretraining data reduces held-out robot action prediction error according to an empirical scaling law and raises the mean success rate on downstream real-robot tasks. After full-corpus pretraining and T800 adaptation, Awaken-HI achieves a mean success rate of 93.75% across eight individual tasks and outperforms GR00T N1.7 and $\pi\_{0.5}$ in both individual and long-horizon evaluations. The same policy generalizes to objects unseen during robot post-training and to new pairings of familiar objects and destinations.
