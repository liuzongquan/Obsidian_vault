---
title: "FinAutoRubric: Expert-Guided Automatic Rubric Generation for Evaluating Financial Research Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.35744"
tags: ["FinAutoRubric", "评分标准生成", "金融Agent"]
---

# FinAutoRubric: Expert-Guided Automatic Rubric Generation for Evaluating Financial Research Agents

提出专家指导的自动评分标准生成框架FinAutoRubric，并发布覆盖78类任务、8类资产的100查询基准。

[阅读原文](https://arxiv.org/abs/2609.35744)

## 内容

arXiv:2609.35744v3 Announce Type: replace
Abstract: Evaluating finance research agents requires rubrics that reflect expert standards and fix the values correct as of an information cutoff. Expert-reviewed finance benchmarks rely on fixed, per-item rubrics, which are costly to extend and cannot encode each institution's own standard. In FinAutoRubric, experts specify reusable evaluation guidance, while agents and code carry out query-specific rubric generation, review, and validation. This expert guidance governs every agent, as prompts and as rules that code enforces, and a Task Bank of reusable criteria carries it across tasks. In long-horizon loops that follow the expert guidance, a writer agent researches every expected value and a reviewer agent verifies it, and failures escalate to a human. On three expert-authored finance benchmarks, its rubrics track expert scoring as closely as the strongest evaluated generator while stating the expert rubric's expected value for more criteria, their scores agree with human grading, and in-house analysts prefer them in a blind review. The released 100-query FinAutoRubric Benchmark, built from in-house analysts' key questions across 78 tasks and eight asset classes, shows that rubrics from an earlier model generation still leave headroom for a later one.
