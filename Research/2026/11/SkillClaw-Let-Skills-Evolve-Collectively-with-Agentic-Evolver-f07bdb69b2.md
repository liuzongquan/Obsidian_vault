---
title: "SkillClaw: Let Skills Evolve Collectively with Agentic Evolver"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.08377"
tags: ["CoT蒸馏", "步骤级审计", "MedQA"]
---

# SkillClaw: Let Skills Evolve Collectively with Agentic Evolver

对医疗CoT蒸馏做步骤级审计：Qwen3-8B学生模型答案指标提升（SC@64 74.7%→84.1%），但每题事实性步骤错误率平均上升16.1个百分点。

[阅读原文](https://arxiv.org/abs/2604.08377)

## 内容

arXiv:2604.08377v3 Announce Type: replace
Abstract: Large language model (LLM) agents such as OpenClaw rely on reusable skills to perform complex tasks, yet these skills remain largely static after deployment. As a result, similar workflows, tool usage patterns, and failure modes are repeatedly rediscovered across users, preventing the system from improving with experience. While interactions from different users provide complementary signals about when a skill works or fails, existing systems lack a mechanism to convert such heterogeneous experiences into reliable skill updates. To address these issues, we present SkillClaw, a framework for collective skill evolution in multi-user agent ecosystems, which treats cross-user and over-time interactions as the primary signal for improving skills. SkillClaw continuously aggregates trajectories generated during use and processes them with an autonomous evolver, which identifies recurring behavioral patterns and translates them into updates to the skill set by refining existing skills or extending them with new capabilities. The resulting skills are maintained in a shared repository and synchronized across users, allowing improvements discovered in one context to propagate system-wide while requiring no additional effort from users. By integrating multi-user experience into ongoing skill updates, SkillClaw enables cross-user knowledge transfer and cumulative capability improvement, and experiments on WildClawBench show that limited interaction and feedback, it significantly improves the performance of Qwen3-Max in real-world agent scenarios.
