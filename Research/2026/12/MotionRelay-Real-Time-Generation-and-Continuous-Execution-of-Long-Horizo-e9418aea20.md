---
title: "MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05191"
tags: ["MotionRelay", "人形机器人", "在线运动生成"]
---

# MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions

提出在线框架MotionRelay协调并发运动生成与全身跟踪，用执行对齐中继、可变前缀训练与四步流蒸馏，在Unitree G1上实现平滑切换与分钟级音乐驱动表演。

[阅读原文](https://arxiv.org/abs/2612.05191)

## 内容

arXiv:2612.05191v1 Announce Type: cross
Abstract: Recent advances in multimodal motion generation and whole-body control have enabled humanoid robots to perform expressive motions conditioned on text or music. However, generating an entire reference trajectory before execution delays motion onset and prevents the robot from responding to new commands mid-motion. Generating reference segments concurrently with tracking reduces startup latency, but each segment must arrive before the execution buffer runs out and continue smoothly from already committed frames. We present MotionRelay, an online framework that coordinates concurrent motion generation and whole-body tracking across segment boundaries and command switches. Its Execution-Aligned Relay synchronizes newly generated segments with the advancing execution timeline while preserving committed frames. Variable-prefix training promotes coherent continuation, and four-step flow distillation enables low-latency synthesis. In simulation, MotionRelay substantially reduces boundary discontinuities at segment boundaries while maintaining motion quality and tracking stability. On a physical Unitree G1 humanoid, MotionRelay enables smooth motion transitions in response to real-time text commands and uninterrupted tracking of minute-long music-driven performance.
