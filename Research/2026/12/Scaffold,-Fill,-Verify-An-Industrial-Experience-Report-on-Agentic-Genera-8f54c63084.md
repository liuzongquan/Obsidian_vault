---
title: "Scaffold, Fill, Verify: An Industrial Experience Report on Agentic Generation of Integration Pipelines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40322"
tags: ["智能体生成", "流水线构建", "工业实践"]
---

# Scaffold, Fill, Verify: An Industrial Experience Report on Agentic Generation of Integration Pipelines

工业实践报告：先规划骨架再并行填充的生成方案，单例成本降低49.3%至74.2%。

[阅读原文](https://arxiv.org/abs/2611.40322)

## 内容

arXiv:2611.40322v1 Announce Type: cross
Abstract: A common design for agentic generators of executable artifacts lets one agent write the whole artifact and then loop over validation, testing and repair. We report on replacing that design in the production pipeline builder of an enterprise integration platform, whose pipelines are written in a proprietary JSON-based domain-specific language. In the scaffolded builder that replaced it, one strong-model call plans the control-flow skeleton, and deterministic passes fix its shape. Small-model calls then fill each step in parallel. The platform validator and a mocked execution in the real engine drive a correction loop that routes each error to the step that caused it. We compared the two builders in two campaigns three weeks apart, with one acceptance criterion for both. In both campaigns the scaffolded builder cost less and built faster; on cases used during development its cost per case was 49.3% lower in the first campaign and 74.2% lower in the second, and its build time 41.0% and 61.9% shorter. It also passed more often in the first campaign (once validator false positives were discounted for both builders); by the second, with both builders near the ceiling, the gap was no longer detectable and the production builder's cost had grown, and on 32 held-out cases we found no difference that did not depend on the measuring instrument. We describe the architecture, a measurement protocol for builders with different internals, and lessons on validator false positives and on benchmarking against a baseline that changes during the study. The scaffolded builder has since replaced the production builder.
