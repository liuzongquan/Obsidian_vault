---
title: "AgentTrustCI: Build-Time Policy, Grounding, and Trajectory Tests for Java LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06674"
tags: ["AgentTrustCI", "Java", "轨迹检查"]
---

# AgentTrustCI: Build-Time Policy, Grounding, and Trajectory Tests for Java LLM Agents

提出Java/JUnit 5框架AgentTrustCI，用策略、接地与轨迹检查验证LLM智能体行为。

[阅读原文](https://arxiv.org/abs/2611.06674)

## 内容

arXiv:2611.06674v1 Announce Type: cross
Abstract: Infrastructure security does not establish whether an LLM agent selected an allowed tool, grounded its answer in tool output, or followed a required workflow. AgentTrustCI is a Java/JUnit 5 framework that expresses these application-layer expectations as policy, grounding, and trajectory checks over recorded traces. A deterministic replay implementation supports repeatable build-time tests; a judge interface provides an extension point for optional semantic evaluation. On 55 synthetic cases spanning seven enterprise domains, the full pipeline correctly classifies all 30 injected faults and 25 passing controls, including ten non-trivial controls, and misses none of 12 designated critical cases. Each single-layer configuration correctly classifies 35 cases because the corpus deliberately isolates ten faults per layer. A grounded answer obtained through a disallowed sequence illustrates the additional coverage of trajectory checks. Repeated measurements quantify validator execution separately from process startup and reporting. These results establish coverage of the authored regression suite, not production accuracy. We describe a production-trace validation protocol, optional LLM-judge integration, and maintenance of expectations as workflows evolve. The contribution is a practical pattern for expressing behavioral contracts within an existing Java release pipeline.
