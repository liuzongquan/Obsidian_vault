---
title: "TacInno: Teaching Vision-Language-Action Models the Contact Dynamics Beyond Vision and Action"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26405"
tags: ["TacInno", "触觉VLA", "接触动力学"]
---

# TacInno: Teaching Vision-Language-Action Models the Contact Dynamics Beyond Vision and Action

提出TacInno以视觉与动作无法解释的触觉残差为训练目标，实机任务平均成功率70.5%。

[阅读原文](https://arxiv.org/abs/2611.26405)

## 内容

arXiv:2611.26405v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) models have recently been equipped with tactile sensing to perceive visually subtle contact events in contact-rich manipulation. However, adding tactile input yields inconsistent gains, and some visuo-tactile VLA models rely little on tactile input, because much of the tactile change, such as the gel deformation during gripper closure, is predictable from visual observations and executed actions. To address this problem, we introduce TacInno, which isolates the contact dynamics that vision and executed actions cannot explain, termed tactile innovation, and uses tactile innovation only as a training target. Specifically, the TacInno tokenizer, conditioned on visual observations and executed actions, compresses the future tactile change into a discrete code, and the policy, TacInno-VLA, learns to predict the code, adding no module for the code at deployment. TacInno-VLA achieves average success rates of 87.5% across six simulation tasks and 70.5% across four real-world tasks, outperforming the strongest visuo-tactile baseline by 10.7 and 9.0 percentage points, respectively. Ablation studies validate the contributions of visual and action conditioning, multi-frame encoding, and auxiliary code prediction. Together, these results demonstrate the effectiveness of tactile innovation as a supervision signal for contact-rich manipulation.
