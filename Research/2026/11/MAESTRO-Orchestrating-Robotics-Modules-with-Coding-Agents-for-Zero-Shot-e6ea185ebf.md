---
title: "MAESTRO: Orchestrating Robotics Modules with Coding Agents for Zero-Shot Generalist Robots"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.00917"
tags: ["MAESTRO", "机器人编程", "VLM Agent"]
---

# MAESTRO: Orchestrating Robotics Modules with Coding Agents for Zero-Shot Generalist Robots

让VLM作为编程Agent调用感知、规划、控制工具库，MAESTRO零样本在桌面任务上匹配或超越VLA模型。

[阅读原文](https://arxiv.org/abs/2511.00917)

## 内容

arXiv:2511.00917v3 Announce Type: replace-cross
Abstract: Today's dominant route to generalist robots scales robotics data to train end-to-end policies. We instead use a vision-language model (VLM) as a coding agent that writes robot programs using a curated library of perception, planning, and control tools. MAESTRO's orchestration harness packages multi-step perception and action procedures into callable tools and guides their use through a plan-act-replan loop, using visual and execution feedback to verify outcomes and recover from failures. With this tool library and harness, MAESTRO matches or surpasses state-of-the-art vision-language-action (VLA) models zero-shot in our tabletop comparison and performs diverse mobile manipulation tasks, without collecting new teleoperation data or invoking a VLA tool. Ablations show that expanding the tool library improves average task progress with the full harness, while adding tools without it does not reliably improve progress. Case studies illustrate MAESTRO's potential for autonomous code improvement across trials, faster execution with VLA tools, and automatic robot data generation. We show that expanding robotics tool libraries together with their orchestration harnesses offers a complementary route to general-purpose robots alongside scaling end-to-end robot training data. Project site: https://maestro-robot.github.io. Code: https://github.com/penn-pal-lab/maestro.
