---
title: "Route-Guided CBF-QP Repair for Safe Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01713"
tags: ["CBF-QP", "VLA安全", "SafeLIBERO"]
---

# Route-Guided CBF-QP Repair for Safe Vision-Language-Action Models

提出Route-Guided CBF-QP Repair，用VLA短程动作块生成绕障进出重接路线，在SafeLIBERO提升安全成功率。

[阅读原文](https://arxiv.org/abs/2611.01713)

## 内容

arXiv:2611.01713v1 Announce Type: new
Abstract: Vision-language-action (VLA) models can generate task-oriented robot actions, but they do not guarantee safe execution in obstacle-rich manipulation scenes. Although CBF-QP safety filters can locally project unsafe actions into a safe set, such correction may push the robot away from the learned task trajectory and leave the VLA policy without a reliable recovery direction. We propose Route-Guided CBF-QP Repair, a post-hoc repair module that uses the short-horizon action chunk predicted by the VLA to detect blocked nominal trajectories and generate entry-exit-rejoin guidance around obstacles. The selected route is added to the CBF-QP objective as a soft guidance term, while the CBF safety constraint remains hard. On SafeLIBERO, our method improves collision avoidance, task success, and SafeSuccess compared with AEGIS. Our project page is available at GitHub.
