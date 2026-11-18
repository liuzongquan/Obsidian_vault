---
title: "Asking What Matters: Disagreement-Guided Ambiguity Detection for Interactive Text-to-SQL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21645"
tags: ["DisGuAD", "Text-to-SQL", "歧义澄清"]
---

# Asking What Matters: Disagreement-Guided Ambiguity Detection for Interactive Text-to-SQL

提出DisGuAD以候选SQL分歧挑选澄清目标，BIRD-Interact奖励提升4.4-8.97分，关键歧义覆盖达82.75%。

[阅读原文](https://arxiv.org/abs/2611.21645)

## 内容

arXiv:2611.21645v1 Announce Type: cross
Abstract: Interactive text-to-SQL requires an LLM agent not only to generate executable SQL, but also to decide which uncertainty to clarify within a limited interaction budget. However, current clarification policies have three limitations: (i) they target surface ambiguity without testing its SQL impact; (ii) they miss ambiguities implicit in schema routes or domain knowledge; and (iii) they spend limited turns on unfocused or redundant questions. These limitations expose a critical challenge: identifying SQL-impacting ambiguity before the intended SQL is known. In this paper, we propose DisGuAD, a Disagreement-Guided Ambiguity Detection framework that specializes clarification selection. DisGuAD treats disagreement among plausible SQL interpretations as direct evidence of which uncertainty matters to the final query. Specifically, it constructs a query-term inventory, elicits contrastive SQL interpretations through complementary probe families, compares their canonical SQL components, and attributes recurring differences to user-facing clarification targets. A lightweight prioritization and dialogue-state mechanism then selects one high-impact unresolved target for clarification. Experiments on BIRD-Interact Lite and Full with two LLM backbones demonstrate consistent improvements in task success and clarification quality. Compared with the original interaction policy, DisGuAD improves normalized Reward by 4.40--8.97 points and raises overall critical-ambiguity coverage from 48.62% to 82.75% and from 45.76% to 85.14%. Its clarification signals further improve two independently designed static text-to-SQL frameworks by up to 13.97 Reward points while keeping their SQL generators fixed. These results demonstrate that disagreement among plausible SQL queries provides actionable evidence for selecting clarification targets that matter to downstream generation.
