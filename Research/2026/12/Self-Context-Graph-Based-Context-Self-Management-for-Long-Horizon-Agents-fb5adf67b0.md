---
title: "Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01681"
tags: ["Self-Context", "长程智能体", "图上下文管理"]
---

# Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents

提出Self-Context图式上下文自管理框架，用可编辑工作图与折叠历史保留关键发现；在三项智能体任务上提升性能与交互效率。

[阅读原文](https://arxiv.org/abs/2612.01681)

## 内容

arXiv:2612.01681v1 Announce Type: new
Abstract: Effective context management is essential for long-horizon agents because context is a finite resource, and context windows of any size remain subject to context pollution and information relevance concerns. However, existing approaches assume that keeping critical findings in the interaction history is sufficient for later decisions and struggle with accumulating context noise and irreversible context compaction. To address these challenges, we propose Self-Context, a graph-based plug-and-play framework between the LLM and its native harness. It allows the LLM to take over context management through two components: graph management for structured exploration and history management for preserving critical interaction details. Graph management records exploration attempts and their findings in an editable working graph. History management uses fold and unfold to replace interaction history with summary notes and restore the original history when needed. Extensive experiments on three agent tasks show that Self-Context improves both task performance and interaction efficiency by keeping critical findings available for later decisions and maintaining exploration coherence.
