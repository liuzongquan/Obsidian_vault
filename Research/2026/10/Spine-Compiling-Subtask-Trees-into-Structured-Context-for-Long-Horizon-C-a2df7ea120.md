---
title: "Spine: Compiling Subtask Trees into Structured Context for Long-Horizon Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37224"
tags: ["编码Agent", "子任务树", "上下文编译"]
---

# Spine: Compiling Subtask Trees into Structured Context for Long-Horizon Coding Agents

提出Spine用work scope与SpineTree将子任务树编译为结构化上下文，集成Codex后SWE-Milestone分数提升11.8%且成本降32.4%。

[阅读原文](https://arxiv.org/abs/2610.37224)

## 内容

arXiv:2610.37224v1 Announce Type: cross
Abstract: Long-horizon coding tasks contain nested subtasks. Typically, agents record interactions sequentially into a growing history, causing context inflation and performance degradation. Compressing or trimming the history without explicit subtask boundaries can discard information needed by unfinished subtasks. Conversely, recursive subagent delegation isolates completed subtasks through child agents by assigning every subtask boundary to delegation, which conflates subtask granularity with executing agent choice, adding execution and coordination overhead. We introduce Spine, an interface and runtime that align model context with subtask nesting and completion. An agent declares explicit subtask boundaries through work scopes, allowing the same agent to execute nested subtasks inline while reserving delegation for independent parallel tasks. The runtime organizes execution in SpineTree, a persistent tree recording subtask relations, local interactions, completion states, and returned results. Before each model call, it compiles the tree into model context just in time, retaining unfinished subtasks' interactions and replacing completed subtasks' details with their results, while preserving prefix-cache reuse.
We integrate Spine into Codex to build SpineCodex. With GPT-5.6 Sol, compared with native Codex, SpineCodex improves SWE-Milestone Score by 11.8% while reducing total cost by 32.4%, improves the average ProgramBench test-pass rate by 17.3%, and improves Mean@5 on eight of the ten evaluated FrontierSWE tasks. On SWE-Milestone, it also achieves a comparable Score to Recursive Subagent at 73.7% lower total cost. We also integrate Spine into Pi through a reusable software package: with Gemini 3.8 Flash and Qwen 3.8 27B, it improves SWE-Milestone Score by 9.5-17.5% and the average ProgramBench test-pass rate by 4.3-8.7% compared with native Pi.
