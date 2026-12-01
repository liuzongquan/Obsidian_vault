---
title: "EA-Bench: Measuring information and action efficiency under imperfect instructions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28846"
tags: ["EA-Bench", "信息不完整", "工具调用"]
---

# EA-Bench: Measuring information and action efficiency under imperfect instructions

发布EA-Bench，评测信息缺失、冗余、冲突下的工具调用与用户交互效率。

[阅读原文](https://arxiv.org/abs/2611.28846)

## 内容

arXiv:2611.28846v2 Announce Type: replace
Abstract: Personal agents help users complete everyday work across digital applications. Many standard benchmarks assume that users provide sufficient information to solve a task. However, agents often encounter incomplete, distracting, or inconsistent information in practice. To systematically study agent inefficiency under such imperfect information, we introduce Efficient Action (EA)-Bench, which evaluates both tool calls and user interactions in work-related tasks. To our knowledge, it is the first benchmark to jointly evaluate tool-call efficiency and user-interaction efficiency under controlled missing, redundant, and conflicting information. We construct 63 base-task instances adapted from existing work-related benchmarks. To guide perturbation design and quantify task requirements, we represent workflows as directed acyclic graphs (DAGs) and examine node-level dependencies to identify where information can be withheld, contradicted, or supplemented with distractors. We use a two-stage validation process combining AI-assisted checks with expert screening to select 232 conditions from 792 initial candidates. We organize these tasks into Easy and Hard tracks by task complexity. Experiments show that imperfect information can reduce accuracy and increase tool-use and user-interaction costs. More concerning, several models obtain apparently correct outcomes by guessing user-specific values without confirmation, revealing potential execution unreliability in current models under imperfect user information.
