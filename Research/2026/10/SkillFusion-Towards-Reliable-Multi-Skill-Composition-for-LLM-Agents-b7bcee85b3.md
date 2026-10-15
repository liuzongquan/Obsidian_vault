---
title: "SkillFusion: Towards Reliable Multi-Skill Composition for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15481"
tags: ["SkillFusion", "多技能组合", "LLM Agent"]
---

# SkillFusion: Towards Reliable Multi-Skill Composition for LLM Agents

SkillFusion用类型化约束编译合并LLM智能体技能，在多技能基准上成功率超未处理加载2.5倍。

[阅读原文](https://arxiv.org/abs/2610.15481)

## 内容

arXiv:2610.15481v1 Announce Type: new
Abstract: Independently authored skills can impose incompatible requirements, competing preferences, and redundant instructions when jointly loaded by an LLM agent. We propose SkillFusion, an offline compiler that reconciles these interactions into a reusable merged skill. Its central idea is to make composition decisions explicit through typed, scoped constraints linked to their source directives. A type-scope gate selects candidate interactions, while selective fallback revisits pairs potentially missed by structural pruning. A classifier identifies interaction types, and an adversarial verifier re-examines uncertain judgments. The resolver applies conditional routing or explicit priorities to hard conflicts, verified abstraction to soft conflicts, and deduplication to redundant instructions. Source-linked checks guide synthesis and compression, and metadata synthesis supports discovery of the merged skill. The resulting artifact retains associated scripts and resources and can be reused across tasks and executor models. SkillFusion achieves the highest mean Success among evaluated non-oracle methods on all three agent benchmarks and on both transfer benchmarks across three executor models. At the largest tested instruction configurations, it achieves over 2.5 times the Success of unresolved multi-skill loading, highlighting the growing value of reconciliation as composition becomes more demanding. The code will be open-sourced after the review process concludes.
