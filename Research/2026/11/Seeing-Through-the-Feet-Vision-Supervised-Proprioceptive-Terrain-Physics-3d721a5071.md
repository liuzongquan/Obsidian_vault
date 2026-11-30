---
title: "Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36777"
tags: ["VisPro-Phys", "本体感知地形", "VLM伪标签"]
---

# Seeing Through the Feet: Vision-Supervised Proprioceptive Terrain Physics Under Occlusion

提出用VLM伪标签监督本体感知地形属性分类的框架，四足机器人实验平均降低振动代价22.7%。

[阅读原文](https://arxiv.org/abs/2611.36777)

## 内容

arXiv:2611.36777v1 Announce Type: cross
Abstract: We present VisPro-Phys, a vision-supervised learning-based framework for estimating terrain physical properties from proprioceptive data to support outdoor navigation. This is motivated by the limitations of exteroceptive sensors to identify occluded terrain. We consider three terrain properties: static friction, stiffness, and geometric roughness. Rather than estimating precise physical property values, which would require costly ground-truth measurements across large-scale outdoor environments, we employ a vision-language model (VLM) to generate pseudo-ground-truth labels for physical property ranges. Given noisy VLM outputs, we formulate the problem as classification of properties into ranges with resolutions feasible for navigation decisions. To support this approach, we collect a multimodal dataset comprising $\sim3.3km$ track length of visual, LiDAR, and proprioceptive data across diverse outdoor terrains, including pavement, sand, mulch, dense vegetation, and rocky surfaces. We train a neural network to predict these vision-generated properties from proprioceptive time-series data. Real-world experiments on a Ghost Robotics Vision 60 quadruped demonstrate an application of the proposed method in avoiding high-risk terrain that exteroceptive sensors fail to identify. Across the evaluated scenarios and compared with baseline methods, our method reduces vibration cost, root-mean-square IMU angular velocity and mean joint effort by 22.7%, 27.2%, 2.4% respectively, on average.
