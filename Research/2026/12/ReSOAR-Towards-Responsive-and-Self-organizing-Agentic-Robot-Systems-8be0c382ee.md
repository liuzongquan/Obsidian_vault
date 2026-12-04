---
title: "ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02952"
tags: ["ReSOAR", "智能体机器人", "中断层级"]
---

# ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems

提出ReSOAR框架，用任务图加快反射与中断层级让智能体机器人可秒级新增技能并即时停机。

[阅读原文](https://arxiv.org/abs/2612.02952)

## 内容

arXiv:2612.02952v2 Announce Type: replace-cross
Abstract: Agentic robot systems, in which multimodal large language models (MLLMs) plan and act through tools, can follow open-ended instructions. When controlling a physical robot that works alongside people, however, they are slow to react and hard to extend: a capable model needs seconds per decision, so a robot told to stop keeps walking until the model finishes its turn, and every new behavior still requires new code or training data. We present ReSOAR, a transferable framework that makes agentic robots responsive and adaptive. It reaches the robot only through a tool interface, so it is not tied to particular hardware, and it keeps the LLM out of the control loop wherever possible. A planner self-organizes each task once, at run time, as a semi-formal task graph: steps in natural language, joined by formal rules for when each starts and stops, with priorities and signals. While it runs, background reflexes driven by a fast decision model and an operating-system-style interrupt hierarchy halt, resume, preempt or redirect the robot directly in code, and the planner is consulted only when something needs its judgment. The same components make the robot adaptive: from a single sentence, optionally with one demonstration, the system composes a new reflex or task graph and has it running within seconds, without collecting data or training any model. We implement ReSOAR with Razmo, an articulated sensor head with color, depth, thermal and audio sensing and onboard compute that lets the robot look around without turning its body and can be mounted on different robots. With Razmo on a Unitree G1 humanoid, ReSOAR carries out open-ended tasks that need a newly acquired reflex, a search conditioned on object relationships, or an active search for a hidden object within a confined area.
