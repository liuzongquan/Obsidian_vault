---
title: "DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01427"
tags: ["DQ-Flow", "人形机器人", "深度监督"]
---

# DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation

提出深度监督视觉运动策略DQ-Flow配合全身执行接口，27自由度人形机器人真实任务严格成功率76.25%。

[阅读原文](https://arxiv.org/abs/2612.01427)

## 内容

arXiv:2612.01427v1 Announce Type: cross
Abstract: Humanoid loco-manipulation requires a robot to coordinate object manipulation with whole-body motions, which continuously change the viewpoint and body configuration, making it challenging for visuomotor policies to maintain reliable execution. To address these challenges, we present an integrated framework that couples a hybrid whole-body execution interface with \textbf{DQ-Flow}, a depth-supervised visuomotor policy for reference generation. The execution interface combines RL-based tracking of root and knee/ankle references with direct waist-arm and gripper commands, and synchronizes these control paths during asynchronous replanning. DQ-Flow predicts references for this interface from RGB observations and proprioception. During training, learnable depth and action queries interact over a shared RGB-proprioceptive spatiotemporal representation, while auxiliary depth supervision encourages query features to capture geometric information useful for action generation. The resulting query representation conditions a flow-matching U-Net through a residual adapter. Depth is only used for training, and we just need a single head-mounted RGB stream and proprioception at deployment. We evaluate the full system on four real-world loco-manipulation tasks using a 27-DoF humanoid, with task-specific policies trained from 100 demonstrations per task. DQ-Flow achieves 61/80 strict successes (76.25\%), compared to 36/80 (45.00\%) for FM U-Net (Base) under the same control and execution settings. A matched $2\times2$ ablation shows complementary benefits from depth supervision and query conditioning, with their combination achieving the best overall performance. Experiments demonstrate reliable whole-body execution under asynchronous replanning across the evaluated real-world humanoid loco-manipulation tasks.
