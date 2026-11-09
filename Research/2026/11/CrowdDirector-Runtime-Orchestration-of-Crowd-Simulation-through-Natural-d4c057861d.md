---
title: "CrowdDirector: Runtime Orchestration of Crowd Simulation through Natural-Language Directives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08763"
tags: ["CrowdDirector", "人群仿真", "自然语言指令"]
---

# CrowdDirector: Runtime Orchestration of Crowd Simulation through Natural-Language Directives

提出CrowdDirector仅在指令变更时调用LLM，将自然语言指令经场景验证后由图神经网络驱动Unity人群仿真。

[阅读原文](https://arxiv.org/abs/2611.08763)

## 内容

arXiv:2611.08763v1 Announce Type: cross
Abstract: Natural language offers an intuitive way to direct a virtual crowd while a simulation is running. Handwritten rules execute efficiently but cannot respond flexibly to varied instructions, whereas asking a large language model (LLM) to control the crowd at every update introduces repeated latency, cost, and the risk of unsupported actions. We present CrowdDirector, a framework that uses an LLM only when the user adds or changes an instruction. The LLM translates the request into a structured instruction, and a scene validator checks whether the entities and actions it references exist in the current Unity scene. Accepted instructions are stored and remain continuously active as the simulation is running. At each simulation tick, a graph neural network uses the current scene state and active instruction to choose an available action and target for each agent, while Unity handles movement, interactions, and animation. The network is trained offline on simulated scenarios, with LLM guidance on how agents should respond to instructions. Our evaluations show the scene validator's feasibility decisions matched human judgements more often than the LLM's own assessment, and on a behavioural benchmark CrowdDirector follows user instructions more closely than handwritten rules while avoiding repeated LLM calls. It therefore provides a practical middle ground between fixed rules and continuous LLM control.
