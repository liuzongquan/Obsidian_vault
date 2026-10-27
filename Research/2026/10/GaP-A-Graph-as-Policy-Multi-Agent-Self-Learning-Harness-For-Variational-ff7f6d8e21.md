---
title: "GaP: A Graph-as-Policy Multi-Agent Self-Learning Harness For Variational Automation Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.05369"
tags: ["GaP", "图即策略", "机器人自动化"]
---

# GaP: A Graph-as-Policy Multi-Agent Self-Learning Harness For Variational Automation Tasks

提出Graph-as-Policy多智能体编码框架，从技能库生成计算图并仿真排练，在8个变异性自动化任务上提升成功率。

[阅读原文](https://arxiv.org/abs/2607.05369)

## 内容

arXiv:2607.05369v2 Announce Type: replace-cross
Abstract: For robots to work reliably in commercial and industrial applications, recent advances in agentic coding systems have potential to combine interpretable robot programming with the open-world adaptability of model-free policies. We focus on "Variational Automation" (VA), a class of tasks that have larger variations in object geometry and pose than fixed automation. Model-free policies often struggle to close the reliability gap for VA tasks, which must be executed persistently and reliably in commercial and industrial applications. Motivated by prior work on Task and Motion Planning (TAMP) and the Robot Operating System (ROS), we introduce Graph-as-Policy (GaP), a multi-agent coding harness that generates directed computation graphs with perception, planning, and control nodes from a Modular Open Robot Skill Library (MORSL). GaP generates an internal simulation environment to rehearse task instances with different graphs in parallel to iteratively refine the graph structure and parameters to improve success rates and throughput. Evaluation with 8 new open VA task benchmarks, 4 in simulation and 4 in real-world, suggests that GaP can achieve success rates that significantly outperform baselines. Details, code, and data: https://graph-robots.github.io/gap
