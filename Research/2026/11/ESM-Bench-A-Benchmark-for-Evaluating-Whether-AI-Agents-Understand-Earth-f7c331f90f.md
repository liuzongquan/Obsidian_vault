---
title: "ESM-Bench: A Benchmark for Evaluating Whether AI Agents Understand Earth System Model Physics and Code"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28477"
tags: ["ESM-Bench", "地球系统模型", "代码Agent"]
---

# ESM-Bench: A Benchmark for Evaluating Whether AI Agents Understand Earth System Model Physics and Code

论文发布ESM-Bench，含6个地球系统模型仓库的60个开发者提交任务，用于评测AI Agent对物理假设与代码的理解。

[阅读原文](https://arxiv.org/abs/2611.28477)

## 内容

arXiv:2611.28477v1 Announce Type: new
Abstract: AI coding agents that modify Earth System Model (ESM) code must preserve both software interfaces and the physical assumptions encoded in them. We introduce ESM-Bench, a benchmark of 60 developer-commit tasks from 6 repositories: Noah-MP, CLM5, SUMMA, ParFlow, MOM6, and VIC. The v5 corpus contains 17 physics-based bug fixes, 16 process-representation modifications, 13 parameterization-scheme selections, and 14 parameter-optimization tasks. Each task includes a scientific objective, parent-commit source files, a reference diff, and three stored prompt variants. An artifact audit confirms that all 60 reference diffs apply to their supplied starting files. We define an eight-item patch-review rubric and audit five archived patch fixtures against the implemented local checkers. None of the five fixture diffs applies to its supplied starting files, yet three text-pattern checkers return a pass. A ParFlow expression replay disagrees with the reference slopes, and a MOM6 pattern check detects an omitted update. Inspection also identifies a retained VIC reference assignment that overwrites the intended vegetation-specific albedo. These findings expose limits of reference patches and local proxies as correctness evidence. The release provides a reproducible corpus and diagnostic tools; complete expert validation, comparative agent performance, and full-model execution remain unmeasured on v5.
