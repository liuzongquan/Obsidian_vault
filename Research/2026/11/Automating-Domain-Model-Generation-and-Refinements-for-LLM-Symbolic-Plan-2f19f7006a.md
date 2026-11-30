---
title: "Automating Domain Model Generation and Refinements for LLM-Symbolic Planning via Semantic-Enriched Agentic Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36182"
tags: ["LLM-DMGR", "PDDL", "域模型生成"]
---

# Automating Domain Model Generation and Refinements for LLM-Symbolic Planning via Semantic-Enriched Agentic Framework

论文提出语义增强的LLM-DMGR框架，从自然语言描述自动生成并细化PDDL域模型，十个规划域上解题率显著优于基线。

[阅读原文](https://arxiv.org/abs/2611.36182)

## 内容

arXiv:2611.36182v1 Announce Type: new
Abstract: Symbolic planning is a solid AI research and application field, which relies on well-defined domain models typically represented in the PDDL planning domain definition language. Automatic construction of such domain models remains a challenging task. Recent advances in large language models (LLMs) have identified the importance of symbolic planning in LLM reasoning, and motivated LLM-symbolic planning as a means to generate PDDL domain models from natural language descriptions. However, due to the semantic ambiguity and the limited self-verification capabilities of current LLMs, existing approaches mainly depend on predefined predicate sets, ground-truth domain models, or human feedback, and may produce syntactically incorrect or semantically inconsistent domain models. To address these limitations, in this paper, we propose a semantic-enriched agentic framework LLM-DMGR to automate domain model generation and refinements for LLM-symbolic planning. Our framework first extracts structured semantic knowledge from concise descriptions of domain actions to enrich LLM-based domain model generation. It then performs action-level refinement to detect syntactic errors and semantic inconsistencies in an action-by-action manner. It further applies plan-level agentic refinement, where each LLM agent utilizes planner feedback to coordinate the refinement process via multi-agent collaboration. Experiments on ten planning domains demonstrate that our approach substantially improves problem-solving rate over representative baselines, highlighting its effectiveness in enhancing domain model generation and refinements, and LLM-based planning.
