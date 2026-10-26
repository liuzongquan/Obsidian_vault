---
title: "Contextual Memory Virtualisation: DAG-Based State Management and Structurally Lossless Trimming for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.22402"
tags: ["CMV", "DAG状态管理", "上下文裁剪"]
---

# Contextual Memory Virtualisation: DAG-Based State Management and Structurally Lossless Trimming for LLM Agents

提出上下文内存虚拟化CMV，以DAG管理Agent会话状态并无损裁剪，平均省20%token。

[阅读原文](https://arxiv.org/abs/2602.22402)

## 内容

arXiv:2602.22402v2 Announce Type: replace-cross
Abstract: As large language models engage in extended reasoning tasks, they accumulate significant state -- architectural mappings, trade-off decisions, codebase conventions -- within the context window. This understanding is lost when sessions reach context limits and undergo lossy compaction. We propose Contextual Memory Virtualisation (CMV), a system that treats accumulated LLM understanding as version-controlled state. Borrowing from operating system virtual memory, CMV models session history as a Directed Acyclic Graph (DAG) with formally defined snapshot, branch, and trim primitives that enable context reuse across independent parallel sessions. We introduce a three-pass structurally lossless trimming algorithm that preserves every user message and assistant response verbatim while reducing token counts by a mean of 20% and up to 86% for sessions with significant overhead by stripping mechanical bloat such as raw tool outputs, base64 images, and metadata. A single-user case-study evaluation across 76 real-world coding sessions demonstrates that trimming remains economically viable under prompt caching, with the strongest gains in mixed tool-use sessions, which average 39% reduction and reach break-even within 10 turns. A reference implementation is available at https://github.com/IngressionLabs/contextual-memory-virtualisation.
