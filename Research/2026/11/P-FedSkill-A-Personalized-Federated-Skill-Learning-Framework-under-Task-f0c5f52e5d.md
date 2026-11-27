---
title: "P-FedSkill: A Personalized Federated Skill Learning Framework under Task Heterogeneity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33707"
tags: ["P-FedSkill", "联邦技能学习", "任务异构"]
---

# P-FedSkill: A Personalized Federated Skill Learning Framework under Task Heterogeneity

论文提出个性化联邦技能学习框架P-FedSkill，通过技能提取、选择与路由应对客户端任务异构。

[阅读原文](https://arxiv.org/abs/2611.33707)

## 内容

arXiv:2611.33707v1 Announce Type: new
Abstract: Skill learning has become an important way to improve agent performance. However, agent trajectories often contain sensitive information and cannot be shared across clients, hindering collaborative skill learning. To tackle this issue, federated skill learning (FSL) has emerged as a solution by distilling trajectories into compact skill representations and uploading them to a central server for sharing. However, existing FSL methods typically share skills based on skill similarity without considering their contributions to heterogeneous tasks across clients, thereby degrading agent performance. To address this challenge, we propose P-FedSkill, a personalized FSL framework that comprises three key components: local skill extraction (LSE), personalized skill selection (PSS), and task-aware skill routing (TASR). Specifically, LSE first extracts skill patches (i.e., task applicability conditions and execution strategies) and task execution outcomes from trajectories. PSS then uses these outcomes to evaluate each skill patch's performance on client tasks and incorporates its task applicability condition to construct a personalized skill set for each client. Finally, TASR adaptively selects a task-relevant subset of skill patches based on their applicability conditions to guide agent execution. We further provide a theoretical guarantee for personalized skill selection in P-FedSkill, and extensive experiments also demonstrate its effectiveness.
