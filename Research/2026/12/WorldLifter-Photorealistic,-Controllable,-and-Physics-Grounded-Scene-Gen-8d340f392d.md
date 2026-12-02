---
title: "WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00969"
tags: ["WorldLifter", "视频生成", "机器人学习"]
---

# WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image

提出物理接地的视频生成框架，从单张真实图像生成动作可控的机器人交互视频，生成的经验可提升真实世界策略表现。

[阅读原文](https://arxiv.org/abs/2612.00969)

## 内容

arXiv:2612.00969v1 Announce Type: cross
Abstract: Scaling robot learning requires large amounts of visual experience paired with robot actions, yet collecting such data in the real world is costly and difficult to scale. Physics simulators offer controllable interactions and accurate dynamics, while foundation video models provide powerful priors for photorealistic generation. However, translating simulated interactions into realistic videos remains challenging, as generated appearance can drift from physical states, particularly under object motion, occlusion, and novel viewpoints. We introduce WorldLifter, a physics-grounded video generation framework that transforms a single real-world image into diverse, action-controllable robot interaction videos. An agent-driven pipeline reconstructs task-relevant objects for physical simulation, while a foundation video model renders their interactions without requiring a complete 3D scene. By grounding visual appearance in simulated geometry through 3D anchors, entity-centric scene memory, and cross-view attention, WorldLifter achieves accurate physical control and consistent visual generation across motion and unseen viewpoints. Experiments show that WorldLifter achieves superior physical accuracy and visual consistency over existing video generation methods. More importantly, policies trained from scratch and pretrained agents both benefit from WorldLifter-generated experience, achieving improved real-world performance and substantially outperforming conventional simulation and video generation baselines.
