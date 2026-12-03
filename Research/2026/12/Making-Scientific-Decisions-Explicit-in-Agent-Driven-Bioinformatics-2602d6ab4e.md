---
title: "Making Scientific Decisions Explicit in Agent-Driven Bioinformatics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03627"
tags: ["VerioBench", "生物信息Agent", "工作流选择"]
---

# Making Scientific Decisions Explicit in Agent-Driven Bioinformatics

VerioBench用290个案例评测Agent工作流选择与失败恢复，无配置在一半以上任务选对工作流。

[阅读原文](https://arxiv.org/abs/2612.03627)

## 内容

arXiv:2612.03627v1 Announce Type: new
Abstract: Reliable agent-driven bioinformatics requires analytical choices that fit the scientific question and corrective actions that preserve the intended analysis. Overall task scores reveal little about where these decisions fail. Here we introduce VerioBench to assess workflow selection and failure recovery in 290 human-reviewed cases derived from 66 public Snakemake workflows. Decisions are tested in fixed contexts with reviewed answers withheld. Across five agent configurations, none identified the reviewed workflow in more than half of selection tasks, and most first-call errors placed it outside the top five. In recovery, one response in ten matched only the reviewed diagnosis or action. In a separate 121-task cohort run with Verio, 97 tasks completed their submitted targets and 92 met the whole-task criterion. Of 23 recorded non-passes, 18 occurred before target completion. Together, these evaluations distinguish decision failures from execution barriers and scoring-rule mismatches.
