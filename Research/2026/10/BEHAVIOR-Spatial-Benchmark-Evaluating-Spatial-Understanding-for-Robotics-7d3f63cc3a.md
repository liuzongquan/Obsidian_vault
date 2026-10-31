---
title: "BEHAVIOR-Spatial Benchmark: Evaluating Spatial Understanding for Robotics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34051"
tags: ["BEHAVIOR-Spatial", "空间理解", "机器人基准"]
---

# BEHAVIOR-Spatial Benchmark: Evaluating Spatial Understanding for Robotics

发布BEHAVIOR-Spatial基准，用空间问答、目标定位与机器人动作评估VLM空间理解与VLA行为。

[阅读原文](https://arxiv.org/abs/2610.34051)

## 内容

arXiv:2610.34051v2 Announce Type: replace-cross
Abstract: Robot tasks require grounding spatial language in physical scenes, but task success alone cannot establish whether spatial instructions are followed. We present BEHAVIOR-Spatial, a benchmark built on BEHAVIOR-1K that measures spatial question answering, point-based target grounding, and robot action to examine how VLM spatial understanding relates to VLA behavior. It comprises 3,256 spatial questions across 49 activities, 1,240 grounding queries across 14 manipulation tasks, and action evaluations covering those 14 tasks and 10 navigation tasks. Our manipulation protocol evaluates held-out configurations and instruction following when the requested target changes within a fixed training layout. The baseline achieves 41.6% on held-out configurations but only 16.1% under changed instructions. VLM adaptation and robot-data pretraining provide limited improvements, whereas oracle visual target cues raise these rates to 60.3% and 38.0%, respectively. Perception evaluations reveal policy-dependent correlations between VLM question-answering and grounding accuracy and VLA manipulation performance. Together, these findings motivate evaluating spatial instruction following alongside task completion and examining when spatial perception performance translates into robot behavior. Project website: https://arielchen07.github.io/behavior-spatial/.
