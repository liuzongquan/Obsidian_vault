---
title: "Synthesis Through Simulation: Generating Coherent Enterprise Data via Scalable Agent-System Interaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10549"
tags: ["STS", "企业数据合成", "工具调用智能体"]
---

# Synthesis Through Simulation: Generating Coherent Enterprise Data via Scalable Agent-System Interaction

提出免schema的数据合成范式STS，让智能体在策略约束的模拟企业环境中执行操作生成数据，平均边际保真度0.88且约束满足率100%。

[阅读原文](https://arxiv.org/abs/2610.10549)

## 内容

arXiv:2610.10549v2 Announce Type: replace
Abstract: Tool-calling agents have become central to enterprise AI, yet training and evaluating them at scale remains severely constrained due to business and legal restrictions on enterprise systems, data, and database schemas. Tabular data synthesis offers a natural alternative, but its effectiveness is fundamentally limited by structural validity and schema availability, while procedure-based approaches yield the opposite weakness, typically lacking distributional fidelity without per-domain authoring. We introduce \*\*Synthesis Through Simulation\*\* (STS), a \*\*schema--free\*\* data synthesis paradigm in which an LLM agent generates data by executing operations against policy-enforcing APIs within simulated enterprise environments. Because data is generated through the same environment that defines what is valid, STS guarantees structural validity by construction while decoupling validity enforcement from distribution modeling, allowing each to be addressed independently. The \*\*Generalist Populator\*\* (GP), STS's domain-agnostic agent, addresses the remaining challenges of distributional fidelity and synthesis scalability: GP achieves \*\*0.88\*\* average marginal fidelity and \*\*100\% constraint satisfaction\*\* across all ten environments \*without access to DB schemas\*, while statistical synthesizers are inapplicable to seven due to necessary seed data requirements, and schema-privileged agents fail 82\% of trajectories on airline environment's tightly coupled workflows due to brittle task composition. We open-source the full framework, all ten environments, and generated datasets at https://github.com/SAP/synthesis-through-simulation.
