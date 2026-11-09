---
title: "NoContactNoWorries: Estimating Contact through Vision and Proprioception for In-Hand Dexterous Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.24450"
tags: ["接触估计", "视觉本体感知", "灵巧操作"]
---

# NoContactNoWorries: Estimating Contact through Vision and Proprioception for In-Hand Dexterous Manipulation

提出融合RGB-D与本体感知的Transformer框架，从视觉推断二值接触作为伪触觉信号，支持灵巧操作。

[阅读原文](https://arxiv.org/abs/2606.24450)

## 内容

arXiv:2606.24450v2 Announce Type: replace-cross
Abstract: Perceiving physical contact is fundamental to dexterous manipulation. While robots often rely on dedicated hardware tactile sensors, humans exhibit a remarkable ability to infer contact by integrating visual information with an innate sense of their body's pose and movement. Inspired by this embodied perceptual skill, we investigate whether a robot can learn to infer contact from vision, an approach that also offers a scalable alternative to tactile hardware specifically for binary contact estimation, which faces practical challenges in cost, fragility, and integration. We present NoContactNoWorries, a transformer-based multimodal framework that fuses RGB-D vision with the robot's proprioception to infer binary contact states as a pseudo-tactile signal for hand-object interactions. We validate by training a single contact prediction model on multiple objects and show that the inferred contact signal supports downstream reinforcement learning agents for in-hand object reorientation, generalizing to novel objects. Experiments in both simulation and on a real-world robot validate our approach, highlighting the feasibility of inferring contact from vision and proprioception. Project Page: https://soham2560.github.io/no-contact-no-worries/
