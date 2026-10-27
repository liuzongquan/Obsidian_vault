---
title: "RubricCraft: Where Solutions Diverge, Criteria Emerge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31707"
tags: ["RubricCraft", "评分量表", "智能体评测"]
---

# RubricCraft: Where Solutions Diverge, Criteria Emerge

由候选解差异自动构造文本评分量表，SpreadsheetBench v2上误判通过率29.5%，低于提示法的42.6%。

[阅读原文](https://arxiv.org/abs/2610.31707)

## 内容

arXiv:2610.31707v1 Announce Type: cross
Abstract: Evaluating language agents on open-ended, artifact-producing tasks is difficult: model-based graders can be inconsistent, while exhaustive programmatic checks are often impractical. Textual rubrics make evaluation criteria explicit, but writing them requires domain expertise. Rubrics generated from task descriptions alone can miss requirements and failure modes that become apparent in attempted solutions. We introduce RubricCraft, which treats rubric construction as the generation of natural-language specifications guided by candidate solutions. Given a task description and independently sampled solver trajectories, RubricCraft compares how each attempt satisfies or violates the task requirements and uses these differences to construct rubric criteria. It applies the criteria to the collected solutions and revises checks that overlook errors or penalize valid alternatives. The resulting rubrics capture partial correctness without requiring any single solution to serve as a complete reference. On SpreadsheetBench v2, against a prompt-only rubric written and applied by the same model, RubricCraft rubrics pass fewer wrong outputs (29.5% against 42.6%), fail none of the outputs the benchmark's own checker accepts, and rank outputs by correctness more often, while separating models as often. Repair on a single attempt leaves grading unchanged, but repair driven by attempts from three model families acts on different tasks, and an evidence audit judges most of those repairs improvements, many on tasks whose reference solution is itself wrong.
