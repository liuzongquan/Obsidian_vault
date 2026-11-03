---
title: "INTERACT: Learning Interaction-Aware World Dynamics from Driving Videos for Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02526"
tags: ["INTERACT", "驾驶世界模型", "槽位表示"]
---

# INTERACT: Learning Interaction-Aware World Dynamics from Driving Videos for Autonomous Driving

提出三阶段槽位式物体中心世界模型，从无标注驾驶视频学习交互动态并蒸馏到轨迹规划，NAVSIM达SOTA。

[阅读原文](https://arxiv.org/abs/2611.02526)

## 内容

arXiv:2611.02526v1 Announce Type: new
Abstract: Safe autonomous driving requires more than recognizing the current scene: the ego vehicle must anticipate how surrounding traffic participants will evolve under its own motion. However, existing end-to-end driving models typically encode scenes into dense visual or BEV features, leaving object-level interactions implicit. We propose (INTERACT INTERaction-aware Action-Conditioned Trajectory learning), a three-stage framework that learns a slot-based object-centric world model from unlabeled driving videos and transfers it to trajectory planning. INTERACT first learns recurrent slots that group dense visual features into temporally structured scene-entity representations without object annotations. It then infers latent ego actions from slot context and video transitions, and uses them to condition future slot prediction, capturing how ego motion and surrounding entities co-evolve. Finally, the learned slots, latent actions, and future slot predictions are distilled into a trajectory planner to guide trajectory generation and selection. Extensive experiments on NAVSIM and nuScenes validate the effectiveness of INTERACT. In particular, it achieves state-of-the-art performance on NAVSIM, with improvements in safety-critical collision metrics.
