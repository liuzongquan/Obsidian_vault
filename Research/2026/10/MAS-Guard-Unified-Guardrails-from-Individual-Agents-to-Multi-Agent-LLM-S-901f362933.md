---
title: "MAS-Guard: Unified Guardrails from Individual Agents to Multi-Agent LLM Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28397"
tags: ["MAS-Guard", "多智能体安全", "护栏"]
---

# MAS-Guard: Unified Guardrails from Individual Agents to Multi-Agent LLM Systems

提出统一防护框架MAS-Guard，在可插桩智能体内部署本地护栏、在系统层用Agent Charter与控制平面做结构与语义校验，六个基准上攻击成功率降低71.5-86.3%。

[阅读原文](https://arxiv.org/abs/2610.28397)

## 内容

arXiv:2610.28397v1 Announce Type: cross
Abstract: Agentic AI extends large language models (LLMs) from generating responses to planning and executing complex workflows, substantially expanding their utility while exposing applications to unsafe actions, information leakage, and adversarial manipulation. Multi-agent systems further expand these capabilities through specialization and collaboration, but distributed authority, heterogeneous roles, and opaque or potentially compromised participants make safeguarding even more challenging. Existing defenses address important individual threats but provide fragmented coverage across local execution, system-level interactions, and enforcement mechanisms. We introduce MAS-Guard, a unified framework that closes this gap for safeguarding single- and multi-agent AI applications containing both instrumentable and opaque agents. Within instrumentable agents, the proposed local Agent Guardrail (A-Guard) layer applies task-specific experts to assess agentic events. At the system level, developer-owned Agent Charters and a Control Plane combine deterministic structural checks of routes, agent capabilities, and message formats with semantic assessments of roles and message content. These complementary layers enable enforcement through a shared set of interventions: allow, reflection, confirmation, and block. Evaluated across six benchmarks covering diverse single- and multi-agent scenarios with three agent LLMs from different providers, MAS-Guard reduces the overall attack success rate by 71.5-86.3% relative to unguarded agents, while meeting the utility reference criterion on benign tasks.
