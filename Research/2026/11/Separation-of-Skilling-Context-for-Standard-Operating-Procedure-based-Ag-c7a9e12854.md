---
title: "Separation of Skilling Context for Standard Operating Procedure-based Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11348"
tags: ["SOP", "技能漂移", "上下文知识"]
---

# Separation of Skilling Context for Standard Operating Procedure-based Agents

提出将SOP与上下文知识分离管理并配合契约感知评测，在8个流程上把功能等价率从12%提升到58%。

[阅读原文](https://arxiv.org/abs/2611.11348)

## 内容

arXiv:2611.11348v1 Announce Type: new
Abstract: Standard Operating Procedures (SOPs) are kept concise for human readability, so LLM agents that generate executable skills from them lack the tacit knowledge and implementation details needed for automation. Human intervention fills these gaps, but must be repeated as SOPs evolve---a problem we call \textit{SOP-skill drift}. We propose managing SOPs and Contextual Knowledge (CK) separately, together with a \textit{contract-aware} evaluation that distinguishes genuine violations from CK-resolved differences. On eight Indeed-derived workflows (single LLM), it raises the functional-equivalence rate from 12\% to 58\%. Under three SOP-revision perturbations, previously extracted CK already covers 79.5\% of newly introduced automation gaps.
