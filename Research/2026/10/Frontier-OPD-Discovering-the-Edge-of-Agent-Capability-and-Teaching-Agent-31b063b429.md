---
title: "Frontier-OPD: Discovering the Edge of Agent Capability and Teaching Agents to Go Beyond"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32802"
tags: ["Frontier-OPD", "Agent蒸馏", "ALFWorld"]
---

# Frontier-OPD: Discovering the Edge of Agent Capability and Teaching Agents to Go Beyond

提出Frontier-OPD，在学生能力前沿用短教师桥接筛选on-policy蒸馏数据，提升多轮智能体表现。

[阅读原文](https://arxiv.org/abs/2610.32802)

## 内容

arXiv:2610.32802v1 Announce Type: new
Abstract: On-policy distillation aligns teacher feedback with a student's current behavior, yet acquiring useful supervision for multi-turn agents requires identifying both where guidance is needed and whether the student can sustain the interaction afterward. We introduce Frontier-OPD, which addresses this problem through the student's learning frontier: decision situations that remain challenging but admit useful autonomous continuation after brief teacher guidance. To operationalize this frontier, Frontier-OPD organizes on-policy experience into a shared-state trajectory graph, where trajectory-balanced aggregation of teacher-student disagreement identifies distinct intervention candidates while preserving the histories needed for replay. Short teacher bridges are then assessed by comparing agreement over the bridge and the ensuing student continuation with an equally long segment of the original trajectory, providing a behavioral proxy for guidance that the current student can build on. Accepted teacher responses augment ordinary distillation data, and fresh rollouts renew the frontier estimate as the policy changes. Experiments on ALFWorld, WebShop, and ScienceWorld report higher mean autonomous performance than the compared distillation baselines across the evaluated student scales and teacher configurations, with ablations indicating complementary effects of candidate selection and guidance filtering. In one ALFWorld timing setting, the additional collection cost is offset by a shorter time to a target success rate.
