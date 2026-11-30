---
title: "MimicX: Policy-in-the-Loop Supervision Refinement for Video-Driven Humanoid Motion Tracking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09055"
tags: ["MimicX", "人形机器人", "运动跟踪"]
---

# MimicX: Policy-in-the-Loop Supervision Refinement for Video-Driven Humanoid Motion Tracking

提出策略在环的监督修正框架MimicX，用执行反馈定位困难片段，12项运动任务完成率由83.3%升至91.7%。

[阅读原文](https://arxiv.org/abs/2610.09055)

## 内容

arXiv:2610.09055v2 Announce Type: replace-cross
Abstract: Human videos provide motion references for humanoid control, yet tracking may fail at brief transitions such as takeoff, landing, and support changes. These failures reveal where fixed objectives and practice distributions need revision. We present MimicX, a policy-in-the-loop framework that uses execution feedback to refine supervision and select the policy from which training continues. Rollout diagnosis identifies difficult motion intervals and affected body regions, coordinating tracking rewards with reset-state sampling. Repeated verification evaluates intermediate checkpoints for uninterrupted execution progress and both world-space and root-local tracking fidelity. Across twelve motion tasks with matched warmstarts and training budgets, MimicX improves held-out completion from 83.3% to 91.7% over an existing motion-tracking baseline. At matched completion, it further reduces mean world-space body tracking error by 30.8% on Broad Jump and 18.4% on Heel-and-Toe Dance. On five video-driven collision-scene tasks, full-motion completion increases from 60% to 80%. These results demonstrate how execution feedback can guide targeted supervision refinement and verified policy continuation for more reliable humanoid motion tracking.
