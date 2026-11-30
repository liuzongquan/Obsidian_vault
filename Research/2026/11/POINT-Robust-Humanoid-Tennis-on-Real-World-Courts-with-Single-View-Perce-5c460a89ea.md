---
title: "POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36413"
tags: ["POINT", "人形机器人网球", "单视角感知"]
---

# POINT: Robust Humanoid Tennis on Real-World Courts with Single-View Perception

提出单激光雷达加本体感知的人形网球框架POINT，真实球场20次试验击球率70%、成功回球率20%。

[阅读原文](https://arxiv.org/abs/2611.36413)

## 内容

arXiv:2611.36413v1 Announce Type: cross
Abstract: Humanoid tennis requires accurate 3D perception and coordinated whole-body control, yet existing systems rely heavily on motion-capture infrastructure, limiting their deployment on ordinary courts. We present POINT, a unified perception-to-action framework that enables reactive humanoid tennis using a single external LiDAR and onboard proprioception. To recover continuous 3D world states from sparse, asynchronous observations, POINT combines multimodal humanoid localization with physics-guided ball tracking, integrating proprioceptive motion, contact constraints, and bounce-aware trajectory refinement. To address uncertain interception decisions, we further introduce an Outcome-Aware Interception Planner that learns contact-time preferences and employs a rollout-supervised Contact-Event World Model to predict racket-ball interactions and return outcomes. This enables execution-aware plan selection from online observations without privileged future information. Under simulated perception, POINT achieves a 79.0% task-return rate, compared with 53.9% for our LATENT reproduction. On a regulation-size outdoor tennis court, POINT achieves a 70% racket-contact rate and a 20% successful-return rate across 20 trials with unmodified balls traveling at approximately 13.1 m/s, despite restricted robot locomotion.
