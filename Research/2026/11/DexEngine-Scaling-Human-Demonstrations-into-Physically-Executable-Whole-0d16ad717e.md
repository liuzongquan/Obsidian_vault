---
title: "DexEngine: Scaling Human Demonstrations into Physically Executable Whole-Robot Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33579"
tags: ["DexEngine", "机器人数据", "物理校正"]
---

# DexEngine: Scaling Human Demonstrations into Physically Executable Whole-Robot Data

提出DexEngine将人手物体演示转为可物理执行的手臂-手轨迹，生成6.5万条轨迹，策略在仿真和真机上优于未物理校正数据。

[阅读原文](https://arxiv.org/abs/2611.33579)

## 内容

arXiv:2611.33579v1 Announce Type: cross
Abstract: A growing body of recent work addresses the retargeting of human hand-object demonstrations to robotic hands. To train whole-robot policies, however, the retargeted motions must be kinematically feasible and physically executable, and be produced efficiently at scale. We present DexEngine, a simulation pipeline that turns human manipulation data into train-ready, physically executable arm-hand trajectories. DexEngine first places each clip's hand-object motion where the arms can reach it, finds an arm motion that follows the human hands, and then corrects the motion in physics simulation with residual reinforcement learning. From nine human hand-object datasets, we generate about 5,200 clips for each of four dexterous hands, augmented into 65,000 trajectories (116 h) and 325,000 episodes (578 h) in total. Even with arms attached, DexEngine tracks objects more accurately than prior floating-hand methods and runs over 10x faster than RL-based ones. Policies trained on our data far outperform those trained on the same clips without physics correction or with the arms attached after a floating-hand correction, showing that fine-tuning data need physics correction. Mid-training on our data further improves them at equal fine-tuning budget, in simulation and on a real robot.
