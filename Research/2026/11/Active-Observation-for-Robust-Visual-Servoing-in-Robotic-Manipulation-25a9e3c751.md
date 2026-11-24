---
title: "Active Observation for Robust Visual Servoing in Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30658"
tags: ["主动观测", "视觉伺服", "双机械臂"]
---

# Active Observation for Robust Visual Servoing in Robotic Manipulation

提出双臂主动观测框架，一臂持RGB-D相机维持共享视野，50次随机试验抓取成功率94%，遮挡恢复耗时1.8秒。

[阅读原文](https://arxiv.org/abs/2611.30658)

## 内容

arXiv:2611.30658v1 Announce Type: cross
Abstract: Robust visual servoing during robotic grasping remains challenging, as approach-phase occlusion frequently disrupts closed-loop control. To address this, we present an active observation framework in which one arm of an existing dual-arm platform carries an RGB-D camera as an active observer while the other executes grasping. The observer repositions to maintain or recover a shared target-gripper view within the feasible shared-view workspace. Occlusion during the final approach is particularly acute: fixed eye-to-hand lacks an active recovery mechanism once the target is hidden, while eye-in-hand can suffer from self-occlusion and sensitivity to hand-eye calibration. The observer first uses an active two-phase viewpoint strategy to align high-precision RGB-D axes with task-relevant error components. If visibility later degrades, an occlusion-triggered exploration module pauses the worker arm and scores candidate viewpoints by observation quality to recover a shared target-gripper view. Because both objects are detected in a single RGB-D image, the resulting Relative Servo Error avoids differencing two independently transformed target and gripper estimates. We evaluate the system on a dual 6-DoF Piper platform using an open-vocabulary detector with text prompts, without task-specific fine-tuning or demonstrations. Across 50 randomized trials per object, the system achieves 94% grasp success versus 76% for a reactive viewpoint baseline and 64% for a fixed camera. On triggered severe-occlusion trials, recovery takes $1.8 \pm 0.6$ s on average.
