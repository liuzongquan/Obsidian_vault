---
title: "Skill-Composer: Requirement-Driven Skill Selection from Multiple Marketplaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30715"
tags: ["Skill-Composer", "技能选择", "智能体"]
---

# Skill-Composer: Requirement-Driven Skill Selection from Multiple Marketplaces

提出将智能体技能获取从排序改为集合选择，按需求组合非冗余技能包并报告能力缺口。

[阅读原文](https://arxiv.org/abs/2611.30715)

## 内容

arXiv:2611.30715v1 Announce Type: new
Abstract: Agent skills have become the primary vehicle through which agents reuse specialized capabilities, yet public skill marketplaces provide skills with individual items: a query, whether matched through keyword or embedding similarity, returns a list of single skills ordered by relevance or by popularity. Such an interface cannot answer the question a developer actually faces: which set of skills should be installed to cover a task's complete requirement? The highest-ranked skills are often functionally redundant, while capabilities that are genuinely required remain uncovered. In this paper, we argue that skill acquisition should be reframed from ranking to set selection. We propose Skill-Composer, an agent-native framework that selects a non-redundant skill bundle for the user requirement, which aims to cover all available required capabilities and report any gaps. Specifically, it clarifies user requirements into atomic requirement points, retrieves and merges candidate skills across fragmented marketplaces, decomposes each candidate's capabilities, and progressively discards overlapping ones, so that each retained skill provides different capabilities. This moves the decision of which skills to acquire from the developer to the agent itself. We position this reframing and sketch its workflow.
