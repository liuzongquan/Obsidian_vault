---
title: "VLN on the Fly: An Onboard Vision-Language Navigation Stack for Aerial Robots"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.20191"
tags: ["机载VLN", "无人机导航", "模块化堆栈"]
---

# VLN on the Fly: An Onboard Vision-Language Navigation Stack for Aerial Robots

提出机载视觉语言导航模块化堆栈，量化VLM接地、深度转3D目标、B样条规划与RL跟踪，15次飞行13次成功。

[阅读原文](https://arxiv.org/abs/2609.20191)

## 内容

arXiv:2609.20191v2 Announce Type: replace-cross
Abstract: Running vision-language navigation fully onboard an aerial robot is hard, since grounding, planning, and control must share limited compute and a single-stage error is difficult to isolate in flight. End-to-end aerial policies fuse these stages into one network, giving up the observability and safety checks a modular stack keeps available. We propose VLN on the Fly, an onboard stack that keeps grounding, planning, and control as separate, inspectable stages. A quantized VLM grounds an instruction to a coarse image cell, depth lifts it to a 3D goal, a fast B-spline planner returns a feasible trajectory, and a pretrained reinforcement learning policy tracks it to motor commands across quadrotors. Across 15 onboard flights over three everyday referents in a controlled indoor volume, the stack reaches the target in 13 of 15 trials with 5.72 cm mean goal error and 39.3% average GPU utilization. In 6 additional cluttered-environment trials, the stack tracks collision-free trajectories under onboard perception gating.
