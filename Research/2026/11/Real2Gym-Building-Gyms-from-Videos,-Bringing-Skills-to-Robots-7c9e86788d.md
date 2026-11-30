---
title: "Real2Gym: Building Gyms from Videos, Bringing Skills to Robots"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37089"
tags: ["Real2Gym", "Real2Sim2Real", "机器人技能"]
---

# Real2Gym: Building Gyms from Videos, Bringing Skills to Robots

提出将视频演示转为仿真训练场并回流真机的Agent框架，真实任务成功率较无技能执行提升55%。

[阅读原文](https://arxiv.org/abs/2609.37089)

## 内容

arXiv:2609.37089v2 Announce Type: replace
Abstract: Real-world videos provide rich demonstrations of manipulation, but turning them into reusable robot skills requires visually aligned environments, executable physical interactions, and mechanisms for learning from experience. We introduce Real2Gym, an agentic Real2Sim2Real framework that turns human and robot demonstrations into interactive simulation gyms and brings skills acquired in simulation to physical robots. The Real2Sim module reconstructs editable scenes, aligns objects and cameras with the input, validates demonstrated or retargeted actions through native physics execution, and generates task-conditioned variations with action-feasibility checks. Within these environments, the agent generates executable code for manipulation stages, observes their outcomes, and distills successful attempts and failures into reusable task procedures, object-relative motions, and recovery strategies. Through a shared perception-and-control interface, these skills guide subsequent execution in simulation and on real robots, with motions adapted to current observations and no updates to the underlying model weights. Extensive evaluations demonstrate that Real2Gym reconstructs high-fidelity simulation environments, where its policy with skills outperforms Agent as Policy by 33.3% in success rate with approximately 44.2% fewer policy-execution tokens. Through Real2Sim2Real experience, it improves real-world success on the same tasks by 55.0% over execution without skills and generalizes to new scenes.
