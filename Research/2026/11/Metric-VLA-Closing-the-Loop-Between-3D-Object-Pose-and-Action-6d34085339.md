---
title: "Metric-VLA: Closing the Loop Between 3D Object Pose and Action"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37830"
tags: ["Metric-VLA", "3D位姿", "LIBERO-Pose"]
---

# Metric-VLA: Closing the Loop Between 3D Object Pose and Action

提出在3D物体位姿与动作间闭环的Metric-VLA，LIBERO-Pose成功率由17.4%升至71.3%，真机ROP达72.7%。

[阅读原文](https://arxiv.org/abs/2611.37830)

## 内容

arXiv:2611.37830v1 Announce Type: cross
Abstract: Vision-language-action (VLA) policies learn diverse manipulation skills from large-scale, task-oriented datasets, yet often struggle with metric instructions such as "move the bottle 10 cm to the right". Following these commands requires tracking the object's motion and determining how much remains to reach the target, quantities that current VLAs typically leave implicit. We present Metric-VLA, which closes the loop directly between 3D object pose and action. A goal reasoner combines visual grounding with geometric composition to translate the instruction into a 3D object goal pose. Two continuous pose tokens provide the action expert with the current pose of the commanded object and its remaining residual to the goal. After each action chunk, a CAD-free tracker fuses visual tracks with gripper kinematics to update the object pose and goal residual. The consequence of acting becomes the next condition for planning. We evaluate metric instructions, spatial relations, and their compositions using the achieved object pose. For this, we introduce LIBERO-Pose and ROP to benchmark simulated and real robot actions. On LIBERO-Pose, Metric-VLA outperforms the strongest of seven learned baselines, raising overall success from 17.4% to 71.3%; on ROP, it improves over $\pi\_{0.5}$ from 24.0% to 72.7%. Project page: https://colin-de.github.io/Metric-VLA/
