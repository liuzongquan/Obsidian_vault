---
title: "RoboRSI: Stable, efficient, and reusable robot self-evolution in complex real-world environments"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 85
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12424"
tags: ["RoboRSI", "机器人自进化", "技能细化"]
---

# RoboRSI: Stable, efficient, and reusable robot self-evolution in complex real-world environments

提出RoboRSI机器人自进化系统，基于自顶向下技能细化，在LIBERO等提升2.7至11.0个百分点。

[阅读原文](https://arxiv.org/abs/2610.12424)

## 内容

arXiv:2610.12424v1 Announce Type: cross
Abstract: A generalist robot should not only perform diverse tasks but also improve through experience, turning what it learns during execution into capabilities that later tasks can reuse. Robot agents that act through code can already repair programs from execution feedback, yet it remains a central challenge to organize this experience around the task structure that gives it meaning, so that each repair is attributed to the responsible capability, supported by execution evidence, and validated before it is reused. We introduce RoboRSI, a robot self-improvement system built on Top-Down Skill Refinement (TSR). TSR decomposes tasks into compound, atomic, and base skills with scoped responsibilities and explicit input--output contracts, attributes each execution outcome to the responsible branch, and confines revision to that branch. Building upon this structure, a Manager, Planner, Engineer, and Reviewer coordinate planning, execution, diagnosis, and the validated release of new skills, while people steer the process through objectives and corrections; stable skill sequences are further consolidated into reusable compound skills. On a mobile manipulator, RoboRSI develops multi-object household cleanup over 104 rounds. In simulation, it achieves the highest success rate on LIBERO, LIBERO-PRO, LIBERO-Plus, and RoboTwin, exceeding the strongest baseline by 2.7 to 11.0 percentage points.
