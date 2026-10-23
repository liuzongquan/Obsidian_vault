---
title: "Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31166"
tags: ["WholeBodyMem", "人形机器人", "目标记忆"]
---

# Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation

提出物体引导的感知记忆WholeBodyMem并发布HuMeGo基准，真实Unitree G1成功率从36.7%升至88.3%。

[阅读原文](https://arxiv.org/abs/2610.31166)

## 内容

arXiv:2610.31166v1 Announce Type: cross
Abstract: Humanoid loco-manipulation in dynamic scenes is non-Markovian: cues vanish as objects change or are hidden, or leave the view as the robot turns and walks, yet whole-body vision-language-action (VLA) policies see only the present. We present WholeBodyMem, an object-guided perceptual memory that keeps the pre-history of object events seen before the robot acts on its goal. SAM3 tracks the task objects, and their events causally select key frames within an adaptive budget, which the action expert reads by cross-attention together with object tokens encoding appearance, geometry and time. We also contribute HuMeGo, a humanoid memory benchmark with six simulated and six real-world Unitree G1 tasks. Keeping the right frames rather than more frames, WholeBodyMem surpasses memoryless and uniform-memory baselines, raising its base policy's success from 29.1% to 72.6% in simulation and from 36.7% to 88.3% on the real robot, while also improving the standard SIMPLE tasks (70.2% to 86.9%).
