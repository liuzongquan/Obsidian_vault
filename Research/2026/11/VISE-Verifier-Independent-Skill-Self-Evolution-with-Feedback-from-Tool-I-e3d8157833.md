---
title: "VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32480"
tags: ["VISE", "技能进化", "工具实现"]
---

# VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations

VISE利用工具实现源码反馈修订Agent技能，在SkillsBench等上任务成功率提升9.14-13.35个百分点。

[阅读原文](https://arxiv.org/abs/2611.32480)

## 内容

arXiv:2611.32480v1 Announce Type: new
Abstract: Agent skills provide reusable workflows that guide LLM agents in using tools. Refining these workflows requires feedback on missing or incorrect instructions, but task-specific verifiers are not always available. We propose VISE (Verifier-Independent Skill Evolution), a scripts-first approach that uses tool implementations to guide skill revision. It extracts tool capabilities, input requirements, usage conditions, and output formats from source code. Using the task request and execution trace, it compares this information with current workflow instructions to identify missing or conflicting steps. It then recommends specific edits to SKILL.md, linking each change to the relevant implementation and usage conditions. We evaluate VISE as an additional revision stage for four evolution methods on SkillsBench and SkillLearnBench. Compared with the corresponding No-verifier conditions, it improves overall average task success by 9.14-13.35 percentage points. The proportion of tasks solved in all three runs increases by 12.36-18.29 points. A case study shows how revised instructions connect tool outputs to later steps. These results support tool implementations as a practical feedback source for skill self-evolution.
