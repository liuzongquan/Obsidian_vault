---
title: "Vision-Language Grounded Semantic Navigation for Autonomous Mobile Robots"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20558"
tags: ["Grounding DINO", "ROS2导航", "语义地图"]
---

# Vision-Language Grounded Semantic Navigation for Autonomous Mobile Robots

基于ROS2整合前沿探索、开放词表检测与深度三维定位的语义导航系统，Gazebo中检测到五个目标中的三个并完成两条指令。

[阅读原文](https://arxiv.org/abs/2611.20558)

## 内容

arXiv:2611.20558v1 Announce Type: cross
Abstract: Language-guided navigation enables mobile robots to interpret natural language commands and navigate toward user-specified targets in unstructured environments. However, integrating open-vocabulary visual perception with classical robotics pipelines for mapping and navigation remains a challenging problem. In this work, we present a complete ROS2-based system that combines frontier-based exploration, open-vocabulary object detection using Grounding DINO, depth-based 3D localization, and semantic mapping to enable end-to-end vision-language grounded navigation in simulation. The system accepts natural language commands such as ``go to the yellow box,'' detects candidate objects from RGB images using text prompts, estimates their positions in the world frame, and generates navigation goals executed by the Nav2 stack. In a Gazebo-based indoor environment with a TurtleBot3 robot, the system autonomously explored the room, detected three of the five target objects, and successfully executed both natural language navigation commands tested, without task-specific training. The results indicate that open-vocabulary grounding models can be integrated into classical navigation pipelines, though performance is limited by detection uncertainty, depth-based localization error, and incomplete exploration coverage. These findings highlight both the feasibility and current limitations of deploying vision-language grounded navigation systems using lightweight, CPU-only architectures.
