---
title: "How to Create a Benchmark: Benchmark Best Practices in the Agentic Era"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05127"
tags: ["基准构建", "评测方法论"]
---

# How to Create a Benchmark: Benchmark Best Practices in the Agentic Era

论文总结智能体基准的生命周期方法，提出四轴评分分类与五阶段构建蓝图。

[阅读原文](https://arxiv.org/abs/2612.05127)

## 内容

arXiv:2612.05127v1 Announce Type: new
Abstract: Frontier AI systems have moved from single-turn instruction following and self-contained reasoning to autonomous, tool-using agents, and are beginning to approach self-evolving workflows. This transition has changed what evaluation must measure. Empirical audits show frequent construct-, task-, and outcome-validity flaws across widely used agent benchmarks, including brittle or incomplete verifiers, exploitable execution harnesses, data contamination, and missing statistical tests. Combining recent evaluation standards, surveys, and security audits with direct benchmark-building experience, this paper outlines a lifecycle methodology for designing agentic benchmarks. We defend four positions: tasks should reflect genuine business and industrial value, be authored and/or specified by domain experts, sit inside the frontier difficulty band, and produce diagnostic outputs rather than only an aggregate mean. We examine two primary engineering bottlenecks in detail: stateful reinforcement-learning (RL) execution environments (tool validity, state isolation, the time-invariance trade-off, and security hardening) and agentic rubric design. For rubrics, we introduce an orthogonal Four-Axis Agentic Rubric Taxonomy (Evaluation Surface, Verification Mechanism, Scoring Semantics, and Criterion Origin), paired with fairness rules, human-judge pilot validation, and control-submission quality assurance. Finally, we illustrate promising directions in practice through ExpertCrowd-SWE (executable multi-file software engineering) and Top-MC (advisory management consulting), and summarize our recommendations in a Five-Stage Agentic Benchmark Blueprint.
