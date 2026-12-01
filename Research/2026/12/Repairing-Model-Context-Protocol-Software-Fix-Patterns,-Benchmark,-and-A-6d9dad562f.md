---
title: "Repairing Model Context Protocol Software: Fix Patterns, Benchmark, and Agent Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39113"
tags: ["MCP修复", "MCP-RepairBench", "修复Agent"]
---

# Repairing Model Context Protocol Software: Fix Patterns, Benchmark, and Agent Evaluation

分析221个MCP服务器修复问题，构建60任务MCP-RepairBench，带评估反馈的修复Agent三次内解决41个任务。

[阅读原文](https://arxiv.org/abs/2611.39113)

## 内容

arXiv:2611.39113v1 Announce Type: cross
Abstract: Model Context Protocol (MCP) servers connect language models to external tools and services. Prior work has characterized where MCP servers fail, but less is known about how developers repair them or how well automated systems can perform these repairs. We analyze 221 issues with verified fixes and classify 197 of those repairs into 10 repair groups and 60 action patterns using independent open coding and affinity diagramming. Fixes change a median of two files and 59 lines. Patch structure differs across repair groups, but we find no significant differences in repair timing. From a separate corpus of bug reports, we construct MCP-RepairBench, a benchmark of 60 real repair tasks from 25 repositories with pinned buggy and fixed revisions, behavioral evaluators, and reproducible offline environments. An MCP-aware repair agent with evaluator feedback resolves 34 tasks on the first attempt and 41 within three attempts, compared with 18 and 26 for a baseline using the same model and per-attempt limits. Remaining failures often involve configuration, packaging, exact response requirements, or changes that must be coordinated across files.
