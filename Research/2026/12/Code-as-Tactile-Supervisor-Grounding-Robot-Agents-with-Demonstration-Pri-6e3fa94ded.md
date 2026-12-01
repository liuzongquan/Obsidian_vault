---
title: "Code as Tactile Supervisor: Grounding Robot Agents with Demonstration Priors and Tactile Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38632"
tags: ["CaTS", "触觉监督", "接触操作"]
---

# Code as Tactile Supervisor: Grounding Robot Agents with Demonstration Priors and Tactile Supervision

CaTS从单次人类演示恢复操作阶段并合成触觉监督器，六个真机与二十个仿真任务平均成功率领先基线。

[阅读原文](https://arxiv.org/abs/2611.38632)

## 内容

arXiv:2611.38632v1 Announce Type: cross
Abstract: Agentic robot systems can synthesize executable Code-as-Policy programs and revise them from feedback. Their success in simulation depends on accurate state information and inexpensive retries. However, these agents fail in real-world contact-rich manipulation because these advantages are difficult to guarantee. Critical physical states are difficult to observe, and physical trial and error is costly. To address these challenges, we present Code as Tactile Supervisor (CaTS), an agentic framework that grounds robot agents with demonstration priors and tactile supervision. At planning time, CaTS analyzes a single human RGB-D demonstration to recover manipulation stages, motion intent, and key contact relations. Using physics-grounded tactile patterns as priors, the agent synthesizes stage-specific supervisors conditioned on this demonstration-derived task context. CaTS then compiles the robot stage plan and synthesized supervisors into a locally executable program. At execution time, raw tactile observations are encoded into contact patterns, which are evaluated by the synthesized supervisors to monitor contact conditions, drive bounded adjustments, and trigger stage transitions. The program runs locally without further foundation-model calls. Across six real-robot and twenty simulated tasks, CaTS outperforms all evaluated baselines in average success rate. Further evaluations demonstrate cross-sensor transfer and efficient local execution. Together, these results highlight the effectiveness of CaTS in grounding robot agents in real-world contact-rich manipulation.
