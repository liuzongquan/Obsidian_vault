---
title: "Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34914"
tags: ["Cairn", "3D轨迹", "冻结VLA"]
---

# Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs

提出Cairn用物体3D轨迹先验在测试时引导冻结VLA，提升位移与避障成功率。

[阅读原文](https://arxiv.org/abs/2611.34914)

## 内容

arXiv:2611.34914v1 Announce Type: cross
Abstract: Vision-language-action models (VLAs) are capable low-level controllers, but they tie where objects go to the layouts they were trained on: when objects are moved or obstacles block the way, they carry them to the wrong place or into collisions. Fine-tuning on new layouts needs robot data for each one and erodes skills the model already has. We introduce Cairn, which keeps the VLA frozen and steers it at test time along learned 3D trajectories of the object in its gripper. A small prior reads point clouds of the scene and the held object, along with its pose when grasped and the instruction, and samples SE(3) trajectories up to its release that lead it around obstacles and turn it to fit through gaps. The prior and the VLA form the two levels of a hierarchical planner in which feedback runs both ways: the VLA's intended motion chooses and reshapes the trajectories, and the chosen one guides the VLA's denoising. Its predicted actions, mapped to the held object's poses through the grasp, are pulled toward the next waypoint, while the VLA's weights stay untouched. Across 1,941 held-out LIBERO scenes with displaced objects and obstacles, Cairn raises the success rate of a frozen {\pi}0.5 from 24.5% to 95.1%, above that of a {\pi}0.5 fine-tuned on our training layouts, without hurting standard LIBERO. On the third-party LIBERO-PRO benchmark, it raises success from 27.3% to 38.0%, and from 54.4% to 81.1% on the episodes it steers. On a real Franka, with a prior trained purely in simulation, it guides the frozen DROID {\pi}0.5 around an obstacle and to a placement at the limit of the arm's reach, where it otherwise fails. All code, models and data will be made public.
