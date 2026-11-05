---
title: "PersonaCodeBench: Evaluating Coding Agents in Persona-driven Human-Interactive Sessions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05739"
tags: ["PersonaCodeBench", "人格化", "编码智能体"]
---

# PersonaCodeBench: Evaluating Coding Agents in Persona-driven Human-Interactive Sessions

论文提出PersonaCodeBench，把用户角色与技术偏好转为可验证要求，评测多轮编码会话。

[阅读原文](https://arxiv.org/abs/2611.05739)

## 内容

arXiv:2611.05739v1 Announce Type: new
Abstract: Coding agents must deliver correct software while respecting users' expertise, preferences, and working conditions. Existing benchmarks increasingly incorporate interaction, yet personalized requirement fulfillment remains underexplored. We introduce PersonaCodeBench, which turns user characteristics into verifiable obligations in persona-driven multi-turn coding sessions. Our persona pool spans roles, technical abilities, interaction preferences, and practical constraints, yielding task-grounded evolved requirements for implementation, permissions, testing, explanation, and delivery. At runtime, a controller governs user simulator responses and requirement disclosure, using online requirement evaluation to provide feedback and advance the interaction. Requirements emerge progressively, with their content, disclosure conditions, and acceptance criteria fixed before evaluation. A completion verifier and a personalization verifier separately assess native correctness and persona fulfillment. Joint pass requires both adherence to the declared budget and compliance with validity conditions. We evaluate all major frontier agents, establish a comprehensive leaderboard, and conduct detailed experimental analyses to validate effectiveness. PersonaCodeBench supports reproducible evaluation of coding agents' ability to meet explicit, personalized user expectations alongside coding objectives.
