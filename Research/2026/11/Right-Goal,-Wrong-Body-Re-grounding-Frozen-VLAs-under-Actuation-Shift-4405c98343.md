---
title: "Right Goal, Wrong Body: Re-grounding Frozen VLAs under Actuation Shift"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20244"
tags: ["ReGround", "VLA", "执行偏移"]
---

# Right Goal, Wrong Body: Re-grounding Frozen VLAs under Actuation Shift

提出推理时方法ReGround，冻结VLA并从无任务电机探索学部署动力学，400ms延迟下π0.5成功率由0.16升至0.90。

[阅读原文](https://arxiv.org/abs/2611.20244)

## 内容

arXiv:2611.20244v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models are capable of producing desired robotic behaviors in ideal settings. However, they often fail when the robot's actuation changes at deployment. For example, remounting, mechanical wear, or command latency changes can lead to failed tasks and unsafe behaviors. To address the inevitable actuation shift, we propose ReGround, an inference-time method that keeps the VLA frozen and re-grounds its intended motion. ReGround learns the deployed robot's dynamics from task-agnostic motor babbling, and then tracks the policy's intended motion while staying close to the policy's own plan. ReGround activates only upon detecting a shift, and needs no rewards, demonstrations, or retraining. We show via two VLAs, eight LIBERO tasks, and five shift settings that ReGround can restore near-oracle success, such as raising $\pi\_{0.5}$'s success from 0.16 to 0.90 under 400 ms latency, while remaining safer than a linear-calibration baseline. Project website and open-source code: https://umersiddique94.github.io/ReGround/.
