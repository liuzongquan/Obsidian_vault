---
title: "RePlan-VLA: Progress-Aware Replanning for Long-Horizon Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23843"
tags: ["RePlan-VLA", "长程操作", "VLA"]
---

# RePlan-VLA: Progress-Aware Replanning for Long-Horizon Vision-Language-Action Models

RePlan-VLA通过进度监测与自适应重规划，将短程VLA能力扩展至长程机器人操作并提升成功率。

[阅读原文](https://arxiv.org/abs/2611.23843)

## 内容

arXiv:2611.23843v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) models have emerged as a promising paradigm for general-purpose robotic manipulation, yet their performance often degrades on long-horizon tasks that require multiple interdependent manipulations. Instead of burdening the VLA policies with long-horizon reasoning, memory, action generation, progress tracking, and error recovery, we argue for leveraging their short-horizon manipulation capabilities within an execution-aware framework. To this end, we introduce \textnormal{\textbf{RePlan-VLA}}, a VLA-agnostic framework that translates a VLA's short-horizon capabilities into reliable long-horizon execution. RePlan-VLA explicitly monitors the robot's motion for progress evaluation, and adaptively revises the future plan based on observed outcomes. We preserve the underlying VLA policy entirely, requiring no additional fine-tuning. Experiments on RoboCasa365 and CALVIN benchmarks show an improvement of 21.9% and 10.4% in success rate over the next strongest baseline. We also validate our approach for real-world deployment on a Franka Research 3 robot.
