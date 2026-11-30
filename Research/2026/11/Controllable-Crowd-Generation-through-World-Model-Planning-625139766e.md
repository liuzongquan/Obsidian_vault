---
title: "Controllable Crowd Generation through World-Model Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09438"
tags: ["Ctrl-CWM", "人群仿真", "世界模型"]
---

# Controllable Crowd Generation through World-Model Planning

提出多智能体可控人群世界模型，结合轨迹生成与运行时控制，支持避障与吸引任务且无需重训。

[阅读原文](https://arxiv.org/abs/2610.09438)

## 内容

arXiv:2610.09438v2 Announce Type: replace
Abstract: When a robot approaches or an obstacle blocks the way, pedestrians may change their paths in real time. Therefore, crowd simulators should reproduce realistic human motion and allow pedestrian paths to be changed during simulation. However, existing methods offer limited flexibility for run-time crowd control. In this paper, we propose Ctrl-CWM, a multi-agent Controllable Crowd World Model that integrates continuous crowd trajectory generation with run-time control. Our key idea is to combine world-model planning with a motion representation learned by predicting pedestrian trajectories annotated in real-world videos. We simulate crowd movements under candidate actions, evaluate each pedestrian's motion with a learned critic, and select actions to guide pedestrians away from obstacles or toward target locations. Users can update these control objectives during simulation without retraining. We assess the crowd generation in various pedestrian entry patterns and the run-time control through avoidance and attraction tasks. Ctrl-CWM outperforms baseline simulators on most generation metrics and achieves higher control compliance. Furthermore, in robot navigation simulations with three fixed navigation methods, Ctrl-CWM consistently produces the socially acceptable pedestrian responses according to the robot's motions.
