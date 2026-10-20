---
title: "RATION: Towards Quantitative Risk-Based Access Control for AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24311"
tags: ["RATION", "风险访问控制", "间接注入"]
---

# RATION: Towards Quantitative Risk-Based Access Control for AI Agents

提出定量风险访问控制框架RATION，跟踪执行中累积风险并分级处置，四个安全基准兼顾安全与任务效用。

[阅读原文](https://arxiv.org/abs/2610.24311)

## 内容

arXiv:2610.24311v1 Announce Type: cross
Abstract: AI agents increasingly interact with external environments to complete complex user tasks. These interactions can lead to unexpected behavior and expose agents to security threats such as indirect prompt injection. Current agent security systems largely protect agents by restricting their actions, which can result in a substantial security-utility trade-off for complex, open-ended tasks. To address this, we propose a quantitative risk-based approach to access control for AI agents that regulates measurable risks accumulated during task execution. As a concrete realization of this approach, we introduce RATION, a security framework that tracks measurable risks associated with agent actions and enforces quantitative constraints throughout execution. RATION first constructs a task-specific policy by combining explicit constraints derived from the user request with implicit risks calibrated from historical executions of similar tasks. During task execution, RATION continuously tracks the accumulated risks and applies different enforcement strategies depending on the type of risk. Extensive experiments on four security benchmarks show that RATION provides strong security while maintaining high task utility across diverse models and environments.
