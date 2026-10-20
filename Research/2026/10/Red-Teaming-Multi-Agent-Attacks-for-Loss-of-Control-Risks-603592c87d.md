---
title: "Red-Teaming Multi-Agent Attacks for Loss-of-Control Risks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24052"
tags: ["MiniLab", "多智能体攻击", "失控风险"]
---

# Red-Teaming Multi-Agent Attacks for Loss-of-Control Risks

构建MiniLab环境演示分布式多智能体攻击，GPT-5.6 Sol单独读取轨迹仅检出7%的成功攻击（单一智能体为87%）。

[阅读原文](https://arxiv.org/abs/2610.24052)

## 内容

arXiv:2610.24052v1 Announce Type: cross
Abstract: AI agents are growing more capable and persistent, and are being deployed in ever larger numbers. As more start collaborating, AI control measures must remain effective when they covertly collude on a harmful objective. We introduce MiniLab, a synthetic series of live services and codebases (5 interconnected services, 249 benign tasks, 8 attack objectives), adapted from internal AI deployment infrastructure. We demonstrate distributed attacks, in which different agents carry out separate attack fragments, and how their covertness evades frontier monitors when reading their trajectories individually. We show how distributed attacks spread across diverse contexts and harmful objectives through 16 human-optimized attacks (weight exfiltration, unmonitored rogue deployment, permission elevation, and more). A frontier monitor, GPT-5.6 Sol, reading each agent separately flags only 7% of successful distributed attacks, compared with 87% when a single agent carries out the same side task. Individual attacks can also be composed into longer attack sequences toward a greater loss-of-control outcome, without any individual agent being flagged. Finally, we tested whether models can plan these covert attacks: even with execution and monitor feedback, the best model-planned attacks succeed covertly against a single-trajectory GPT-5.6 Sol monitor in at most 25% of executions, compared with 80% for human-crafted plans, though this may scale with model capabilities. By turning worst-case coordinated attacks into reproducible red-team cases, our work provides a foundation for preventing locally benign agent actions from accumulating into system-level loss of control.
