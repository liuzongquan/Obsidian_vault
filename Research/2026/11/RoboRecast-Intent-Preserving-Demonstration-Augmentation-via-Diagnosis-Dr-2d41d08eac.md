---
title: "RoboRecast: Intent-Preserving Demonstration Augmentation via Diagnosis-Driven Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32622"
tags: ["RoboRecast", "机器人操作", "演示增强"]
---

# RoboRecast: Intent-Preserving Demonstration Augmentation via Diagnosis-Driven Optimization

提出智能体优化框架，在仿真中诊断并修正场景与动作参数，保持原任务意图以增强机器人演示。

[阅读原文](https://arxiv.org/abs/2611.32622)

## 内容

arXiv:2611.32622v1 Announce Type: cross
Abstract: Collecting diverse real-world manipulation demonstrations is costly, motivating the use of simulation to augment existing demonstrations for robot policy learning. When objects, layouts, or robots change, transferring motions from a source demonstration can produce behavior that is semantically implausible or physically infeasible in the new setting. We introduce RoboRecast, an agentic optimization framework that preserves the interactions required by the source task while jointly optimizing the simulated scene and robot motion to make those interactions executable in the target setting. When an interaction fails, the agent uses simulation feedback to diagnose the cause, revise the relevant scene or motion parameters, and test whether the revision resolves the failure. This flexibility allows RoboRecast to generate synthetic data from both human and robot demonstrations and to adapt them to new layouts, objects, and robot embodiments. When target demonstrations are available, adding RoboRecast data improves policy success on both real-world single-arm and simulated bimanual tasks. Even without demonstrations in the target configuration, RoboRecast adapts source demonstrations to support policy learning with new objects or robot embodiments.
