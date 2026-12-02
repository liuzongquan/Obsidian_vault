---
title: "World Action Models Are Strong Semi-Supervised Imitation Learners"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02020"
tags: ["WAM", "半监督模仿学习", "世界动作模型"]
---

# World Action Models Are Strong Semi-Supervised Imitation Learners

证明世界动作模型在半监督模仿学习中仅用少量视频-动作数据即可匹配全动作监督效果。

[阅读原文](https://arxiv.org/abs/2612.02020)

## 内容

arXiv:2612.02020v1 Announce Type: new
Abstract: World action models (WAMs) jointly predict future video and robot actions, but post-training them relies on costly teleoperated actions for every demonstration. Semi-supervised imitation learning (SSIL) instead learns from a small set of video-action demonstrations and a much larger set of video-only demonstrations of the same tasks. We show on two simulated benchmarks that a WAM post-trained in this setting matches one post-trained with all actions, whereas the small video-action set alone falls far behind. Unlike earlier SSIL methods, the WAM needs no inferred actions. To understand the mechanism, we design probes and causal tests and find that the two parts of the policy need different amounts of data to generalize. Future prediction maps the current frame to an imagined future and needs many videos, which many video-only demonstrations supply. The action readout maps this future to actions and needs only a few video-action demonstrations. This suggests a collection rule: for a new condition, record video-only demonstrations first and add a few video-action demonstrations only where the readout does not transfer.
