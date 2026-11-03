---
title: "From Apparent Search Gains to Selection Failures: Auditing Test-Time Inference in Structured Workflow Planning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00579"
tags: ["测试时搜索", "选择失败", "工作流规划"]
---

# From Apparent Search Gains to Selection Failures: Auditing Test-Time Inference in Structured Workflow Planning

在DisasterBench将推理分为发现、结构校验与选择三阶段，发现多数投票在10-19%任务上漏选正确工作流。

[阅读原文](https://arxiv.org/abs/2611.00579)

## 内容

arXiv:2611.00579v1 Announce Type: new
Abstract: Test-time search can improve structured planning, but when methods differ in prompts, post-processing, and selection, it is unclear what an observed gain should be attributed to. We study this question on DisasterBench, where models compose typed multi-tool workflows, by decomposing inference into three observable stages: whether a correct workflow is discovered, whether it survives structural validation, and whether it is finally selected. Comparing independent sampling, a nominal tree-search configuration, and multi-operator search under controlled inference budgets on two model families, we find that (i) the nominal tree-search configuration realizes non-adaptive complete-workflow sampling, and independent sampling with its expansion prompt reproduces its candidate discovery without constructing a tree; (ii) structural validation never removes the last correct workflow in our evaluated candidate pools, whereas majority voting leaves a discovered correct workflow unselected on 10-19% of tasks per pool, with an audit confirming substantive tool-choice or information-flow errors in 57 of 60 examined cases; and (iii) a tool-specification-aware verifier recovers some of these losses but overturns more correct decisions than it fixes. Our results motivate auditing realized rather than nominal inference pipelines, and reporting discovery, validity, and selection separately.
