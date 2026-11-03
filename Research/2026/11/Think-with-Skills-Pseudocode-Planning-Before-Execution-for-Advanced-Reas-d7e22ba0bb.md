---
title: "Think with Skills: Pseudocode Planning Before Execution for Advanced Reasoners"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02830"
tags: ["Think with Skills", "伪代码规划", "SkillsBench"]
---

# Think with Skills: Pseudocode Planning Before Execution for Advanced Reasoners

训练推理模型先将技能转为伪代码计划再执行，SkillsBench任务成功率由35.0%升至62.0%。

[阅读原文](https://arxiv.org/abs/2611.02830)

## 内容

arXiv:2611.02830v1 Announce Type: new
Abstract: Language model agents often struggle with complex tasks even when equipped with expert-written skills. Such skills encode declarative knowledge, whereas successful execution requires procedural knowledge tailored to the task at hand. Natural language skills may leave conditions and dependencies implicit, and tasks involving multiple skills further require agents to coordinate intermediate results and execution order. We introduce Think with Skills, a method that trains reasoning models to turn relevant skill descriptions into task-specific pseudocode plans before execution. The pseudocode explicitly represents operations, conditions, intermediate results, and dependencies, providing a structured bridge from skill descriptions to agent actions. We construct training data that pairs tasks and skills with pseudocode plans and execution trajectories, use supervised fine tuning to initialize this behavior, and further optimize end-to-end task performance with Group Relative Policy Optimization. On SkillsBench, Think with Skills raises task success from 35.0% to 62.0%. These results show that proceduralizing expert knowledge before execution substantially improves skill use.
