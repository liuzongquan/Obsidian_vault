---
title: "SkillACE: Fine-Grained Agent Skill Evolution via an Adaptive Error Taxonomy"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37670"
tags: ["SkillACE", "错误分类", "Agent技能"]
---

# SkillACE: Fine-Grained Agent Skill Evolution via an Adaptive Error Taxonomy

提出SkillACE从执行失败中归纳自适应错误分类体系并为每类维护细粒度技能，四个Agent基准平均提升11.5分。

[阅读原文](https://arxiv.org/abs/2611.37670)

## 内容

arXiv:2611.37670v1 Announce Type: new
Abstract: Skill self-evolution enables large language model (LLM) agents to accumulate reusable procedural knowledge from execution experience without updating parameters. Existing methods either consolidate this experience into a single shared Skill or maintain a library of Skills, each revised with feedback from the tasks that invoke it. Tasks sharing a Skill, however, often fail for different reasons, so each revision mixes unrelated errors and a rule that fixes one error interferes with other tasks. We argue that error categories are the natural unit for organizing and revising Skills, because failures that share an error call for the same correction. Since these errors vary across environments and only surface during execution, we propose SkillACE, which induces an adaptive error taxonomy from observed failures and pairs each category with one fine-grained Skill revised only with that category's failures. Because this pairing persists throughout evolution, the correction for each error accumulates in its own Skill. On four agentic benchmarks, SkillACE outperforms all compared baselines, improving the average score by 11.5 points over using no Skill, and its Skills transfer effectively to other LLMs. These results establish the adaptive error taxonomy as an effective unit for accumulating agent experience.
