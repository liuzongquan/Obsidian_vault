---
title: "AR-WAM: efficient streaming world-action modeling for autonomous driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21851"
tags: ["AR-WAM", "世界动作模型", "自动驾驶"]
---

# AR-WAM: efficient streaming world-action modeling for autonomous driving

提出因果视频骨干的流式世界-动作模型，NAVSIM-v1上监督训练91.5、强化学习后94.0 PDMS。

[阅读原文](https://arxiv.org/abs/2611.21851)

## 内容

arXiv:2611.21851v1 Announce Type: cross
Abstract: Autonomous driving requires anticipating how traffic will evolve while responding quickly to new observations. Video foundation models offer the first ability, but repeated history encoding and iterative video generation make them costly to use for driving. We present AR-WAM, an efficient streaming world-action model that combines autoregressive temporal modeling with single-pass future conditioning. Because its video backbone is causal, AR-WAM updates its visual context incrementally, reusing past computation and conditioning future prediction on observed motion. We further hypothesize that future features computed from recent observations can improve generalization in dynamic traffic without iterative video generation. AR-WAM therefore obtains these features in one forward pass and uses them to condition trajectory generation, and reinforcement learning then improves the policy through direct optimization of driving rewards. With a single front camera, AR-WAM achieves 91.5 PDMS after supervised training and 94.0 after reinforcement learning on NAVSIM-v1, outperforming the compared strong end-to-end world-action models. In a dynamic setting of continuous driving, supervised AR-WAM keeps its visual history across decisions and outperforms strong world-action baselines.
