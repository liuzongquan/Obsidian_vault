---
title: "Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04817"
tags: ["Wand3D", "相机迁移", "机器人操作"]
---

# Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation

提出Wand3D让机械臂通过短促扫掠自定位相机，并将外置与腕部观测对齐融合到规范机器人坐标网格，五个RLBench任务40个未见位姿平均成功率72.8%。

[阅读原文](https://arxiv.org/abs/2612.04817)

## 内容

arXiv:2612.04817v1 Announce Type: cross
Abstract: We study how to reuse a trained manipulation policy after its external camera is moved, without target-view demonstrations or fine-tuning. Such moves are common when workstations are reconfigured and can sharply reduce policy success even though the task remains unchanged. We propose Wand3D, in which the robot locates the camera itself through a short, task-independent arm sweep. Using the recovered pose, Wand3D aligns and fuses external and wrist observations in a canonical robot-frame grid, whose locations retain the same physical meaning across camera placements. This representation enables the trained policy to operate with unchanged parameters. In simulation on five RLBench tasks and 40 unseen camera placements, half outside the training range, Wand3D achieves 72.8% average closed-loop success, 17.6 percentage points above the strongest baseline, which receives the same estimated poses. Average success is only 0.7 points lower outside the training range. Replacing the estimated poses with ground truth changes average success by less than two points in either camera set.
