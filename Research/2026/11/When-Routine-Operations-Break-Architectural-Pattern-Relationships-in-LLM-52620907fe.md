---
title: "When Routine Operations Break Architectural Pattern Relationships in LLM Agent Harnesses"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09088"
tags: ["PatternOps", "智能体框架", "护栏失效"]
---

# When Routine Operations Break Architectural Pattern Relationships in LLM Agent Harnesses

研究五种LLM智能体框架，常规操作可静默破坏护栏与自治控制等架构模式关系，导致策略失效与违规操作执行。

[阅读原文](https://arxiv.org/abs/2611.09088)

## 内容

arXiv:2611.09088v1 Announce Type: cross
Abstract: LLM agent harnesses distribute tool mediation, state management and safety guardrails across native services, independently written plugins and configuration. Routine operations can change the runtime order or retained state that architectural pattern relationships require, without any code change. We study five relationships associated with the Guardrail Enforcement Point, Autonomy Controller and Blackboard patterns across five released harnesses, analysing a main sample of fourteen independently written plugins. Using PatternOps, our assessment procedure, we trace requirements from pattern descriptions, provider documentation and deployment profiles to the providers that realise them and the records that decide them. We then compare alternative allocations under supported operations. Such operations broke relationships silently: after a plugin was reapplied or an allow rule saved, policy stopped evaluating edits while every plugin stayed active, and a prohibited edit executed. Which alternatives qualified depended on the requirement. Allocations that kept the required order, or kept or rebuilt the needed state, held on their tested paths and operation sequences, while others prevented prohibited effects but missed edits rejected elsewhere. In these harnesses, a pattern relationship is a property of the running system and its history, so architects should evaluate it against the decision paths, state lifetimes and operation sequences their deployments use.
