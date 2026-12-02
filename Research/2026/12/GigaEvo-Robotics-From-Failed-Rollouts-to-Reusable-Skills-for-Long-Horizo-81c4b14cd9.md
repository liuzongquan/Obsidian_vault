---
title: "GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02290"
tags: ["GigaEvo-Robotics", "长程操作", "技能库"]
---

# GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

提出进化式机器人控制器开发框架，将失败rollout蒸馏为技能库，BEHAVIOR-1K平均Q分0.689。

[阅读原文](https://arxiv.org/abs/2612.02290)

## 内容

arXiv:2612.02290v1 Announce Type: cross
Abstract: Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinement, and reuse of robot controllers. The framework combines coding agents, rollout-driven program refinement, and quality-diversity search to evolve executable closed-loop controllers operating on RGB or RGB-D observations and proprioception. Evaluating each offspring and its parent on identical task configurations yields paired rollouts that reveal improvements and regressions and guide evolutionary selection. Experience accumulated during search is distilled into a persistent library of executable skills, textual insights, and complete planners, allowing subsequent searches to build upon previously developed solutions. We conduct an extensive evaluation of GigaEvo-Robotics on long-horizon mobile manipulation, with evolved planners achieving a mean task-level Q-score of 0.689 across the 14 reported BEHAVIOR-1K tasks and perform manipulation tasks in previously unseen RoboCasa365 kitchens without further adaptation. We also evaluate real-to-sim-to-real transfer across different robot embodiments and test the controllers on memory-intensive tabletop tasks, where they achieve 98.36% success across 90 MIKASA-Robo-VLA tasks and 99.63% on RoboMME Original. Project website: https://gigaevo-robotics.github.io
