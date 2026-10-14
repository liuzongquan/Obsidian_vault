---
title: "SpecGuardBench: Can Coding Agents Construct Reliable Validation Harnesses from Natural Language Specifications?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16870"
tags: ["SpecGuardBench", "验证测试", "编码智能体"]
---

# SpecGuardBench: Can Coding Agents Construct Reliable Validation Harnesses from Natural Language Specifications?

构建291项任务的SpecGuardBench，发现编码智能体构建验证器时更易模仿参考实现而非规格。

[阅读原文](https://arxiv.org/abs/2610.16870)

## 内容

arXiv:2610.16870v1 Announce Type: new
Abstract: As coding agents become more capable, tests remain the primary evidence for judging whether their code is correct. Yet passing available tests does not establish that an implementation satisfies its natural language specification. Reliable validation requires checks that faithfully capture the specification and scenarios that thoroughly exercise the code, but current benchmarks provide limited insight into whether agents can construct such evidence themselves. We introduce SpecGuardBench, a benchmark of 291 tasks from 13 real-world repositories, covering 8 types of verification logic such as functional postconditions and interaction protocols. Given a natural language specification, repository context, and a reference implementation, an agent constructs a validation harness comprising executable checks and test scenarios. The checks should reject implementations that violate the specification while accepting those that satisfy it, and the scenarios should thoroughly exercise the code. Across four proprietary and open-weight coding agents, none constructs a harness scored as faithful on the benchmark's implementations for more than 63% of the tasks. The bottleneck lies less in exploring test scenarios than in constructing checks that faithfully reflect the specification. Specifically, the agents show a clear tendency to write checks that mirror the reference implementation rather than the specification, and therefore reject implementations that the specification permits.
