---
title: "Agent as Policy for Robotic Manipulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.12541"
tags: ["Agent as Policy", "机器人操作", "代码智能体"]
---

# Agent as Policy for Robotic Manipulation

让通用编码智能体直接编写程序驱动机器人，八个真实任务中七个成功率超80%，并可通过复用程序缩短执行时间。

[阅读原文](https://arxiv.org/abs/2609.12541)

## 内容

arXiv:2609.12541v4 Announce Type: replace
Abstract: We demonstrate that a general-purpose coding agent can directly drive a physical robot throughout task execution without any task-specific or environment-specific training. We introduce Agent as Policy (AGP), which places task planning and execution under the agent's control. Given a task and a robot interface, the agent interprets visual evidence, writes executable programs, issues motion commands, and revises its actions in response to physical outcomes. This brings the agent's reasoning and programming capabilities into continuous interaction with the physical world. We study AGP across multiple real-world manipulation tasks spanning precision manipulation, dynamic motions, and deformable objects. These include assembly from human videos, block construction from goal images, dice flipping, targeted throwing, and bimanual towel folding. AGP achieves success rates of at least 80% in seven of eight task configurations and significantly outperforms previous agentic robot systems. We further study efficiency through task experience accumulation and find that reusing saved procedures and programs shortens execution time across repeated trials. These findings support a path for general-purpose agents to act as robot policies, extending their autonomy to physical manipulation through runtime reasoning, programming, and interaction.
