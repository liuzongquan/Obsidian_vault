---
title: "Kimodo-Policy: Learning Kinematic Action Models for Humanoid Loco-Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11554"
tags: ["Kimodo-Policy", "人形机器人", "运动学动作模型"]
---

# Kimodo-Policy: Learning Kinematic Action Models for Humanoid Loco-Manipulation

提出运动学动作模型范式，Kimodo-Policy以冻结文本到运动骨干加ControlNet视觉条件，HumanoidArena成功率72.14%、真机8任务均值60%。

[阅读原文](https://arxiv.org/abs/2611.11554)

## 内容

arXiv:2611.11554v1 Announce Type: cross
Abstract: Humanoid loco-manipulation requires continuous coordination of high-dimensional whole-body motion to realize task objectives. While vision-language-action models and world action models transfer semantic and visual-dynamics priors to robot control, these priors do not necessarily capture the structure of robot motion. We introduce Kinematic Action Models (KAMs), a paradigm that treats whole-body motion as a direct pretraining target and uses a pretrained motion generator as the primary action-generation backbone. KAMs ground learned temporal and cross-body coordination priors through task conditioning, visual observations, and execution feedback. We present Kimodo-Policy as an initial instantiation, combining a frozen Kimodo text-to-motion backbone with lightweight ControlNet-based visual conditioning. A root-body-hand hierarchy coordinates locomotion and manipulation, while motion-history conditioning and repeated action-chunk prediction bridge motion synthesis and closed-loop control. Following large-scale loco-manipulation pretraining, the policy achieves the highest overall success among compared policies on multi-task HumanoidArena (72.14%), competitive performance on SIMPLE, and 60% mean success across eight real-world tasks, with 678M parameters (92M trainable). Ablations support the contribution of the pretrained motion backbone. Together, these results provide initial evidence for motion generation as a complementary foundation for humanoid action learning.
