---
title: "EnRealWorld: 4D World Creation as Agentic Engineering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36327"
tags: ["EnRealWorld", "4D世界", "Agent工程"]
---

# EnRealWorld: 4D World Creation as Agentic Engineering

论文把4D世界创建建模为Agent工程过程，由管理、工程、研究三角色协同产出可执行交互世界，并验证经验可跨任务迁移。

[阅读原文](https://arxiv.org/abs/2611.36327)

## 内容

arXiv:2611.36327v1 Announce Type: new
Abstract: Interactive 4D worlds provide controllable environments for Physical AI, but visual realism and successful demonstration replay do not ensure reliable behavior under sustained interaction or external intervention. Creating executable worlds from heterogeneous inputs requires clarifying requirements, coordinating geometry and dynamics, and obtaining diagnostic feedback. We introduce EnRealWorld, which formalizes 4D world creation as agentic engineering. It is a sequential decision process that couples specification refinement, world construction, proactive investigation, and cross-task experience accumulation. The Manager maintains a testable, implementation-independent specification, and the Engineer builds and revises candidate worlds. The Researcher independently selects observations and interventions to uncover hidden failures. Cross-verification and deliberation guide revision and delivery, while construction tools, probe cases, and decision rules support subsequent tasks. We evaluate EnRealWorld on benchmark and open-ended world creation tasks and examine how experience transfers across tasks. Across models and tasks, EnRealWorld improves task completion, input fidelity, and physical responses to interventions, while accumulated experience transfers across tasks and agents, indicating its potential for scalable 4D world creation. The project page is available at https://zihanguo1024.github.io/EnRealWorld/.
