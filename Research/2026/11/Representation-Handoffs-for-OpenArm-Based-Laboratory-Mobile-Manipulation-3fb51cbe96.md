---
title: "Representation Handoffs for OpenArm-Based Laboratory Mobile Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.07154"
tags: ["OpenArm", "移动操作", "实验室自动化"]
---

# Representation Handoffs for OpenArm-Based Laboratory Mobile Manipulation

展示OpenArm实验室移动操作原型，以表示交接整合语言、感知、规划与安全执行。

[阅读原文](https://arxiv.org/abs/2608.07154)

## 内容

arXiv:2608.07154v2 Announce Type: replace-cross
Abstract: Open-source robotics and foundation models have lowered the barrier to embodied AI, yet language-guided laboratory automation still requires reliable alignment from instructions and observations to safe actions. This field report presents an OpenArm-based mobile manipulation prototype for laboratory-style tasks, built by integrating dual OpenArm manipulators with a mobile base, vertical slide, RGB-D sensing, lidar-based mapping, ROS2/MoveIt execution, and profile-defined skill interfaces. The system is organized around representation handoffs: natural language requests are constrained into registered skill calls, sensor observations are grounded into maps and object poses, object priors provide role and skill constraints, and runtime bindings compile validated skills into executable motion goals. We use dry-run traces and startup checks to evaluate this integration path, showing how the prototype exposes missing calibration, incomplete object assets, and unfinished real-scene visual grounding as explicit deployment blockers. These intermediate representations serve as practical debugging interfaces for integrating language, perception, planning, and robot safety in embodied systems.
