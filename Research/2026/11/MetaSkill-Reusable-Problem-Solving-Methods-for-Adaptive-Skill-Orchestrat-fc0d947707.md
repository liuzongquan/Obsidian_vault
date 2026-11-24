---
title: "MetaSkill: Reusable Problem-Solving Methods for Adaptive Skill Orchestration in LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29274"
tags: ["MetaSkill", "技能编排", "方法选择"]
---

# MetaSkill: Reusable Problem-Solving Methods for Adaptive Skill Orchestration in LLM Agents

论文提出MetaSkill两层框架复用解题方法，在SkillsBench与ToolHop上比最强基线高3.51-13.48%。

[阅读原文](https://arxiv.org/abs/2611.29274)

## 内容

arXiv:2611.29274v1 Announce Type: new
Abstract: Reusable skills provide specialized procedures, but large language model (LLM) agents must still determine how to organize and adapt their use. We introduce MetaSkill, a two-layer framework for reusing problem-solving methods across tasks and domains. The method layer selects from 26 curated methods and binds abstract roles to task objects. The execution layer uses the instantiated method to identify intermediate objectives, coordinate native skills, and guide repair or method reselection. On 89 SkillsBench tasks and 995 ToolHop examples, MetaSkill outperforms the evaluated baselines in all six configurations, with accuracy gains of 3.51-13.48% over the strongest baseline. Ablations support explicit method-guided orchestration beyond direct method injection and further gains from method reselection.
