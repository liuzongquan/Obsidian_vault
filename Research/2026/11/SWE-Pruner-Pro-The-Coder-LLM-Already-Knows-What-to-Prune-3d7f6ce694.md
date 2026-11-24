---
title: "SWE-Pruner Pro: The Coder LLM Already Knows What to Prune"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.18213"
tags: ["SWE-Pruner Pro", "上下文剪枝", "SWE-Bench"]
---

# SWE-Pruner Pro: The Coder LLM Already Knows What to Prune

提出SWE-Pruner Pro直接在编码智能体内部用自身隐表示逐行裁剪工具输出，最多节省39%token，MiMo-V2-Flash上SWE-Bench Verified解出率提升3.8%。

[阅读原文](https://arxiv.org/abs/2607.18213)

## 内容

arXiv:2607.18213v2 Announce Type: replace
Abstract: Pruning long context for coding agents has been a vital technology for efficient context management. While existing context pruning methods such as SWE-Pruner realize this by attaching a separate code classifier, we find the agent itself encodes internal representations indicating the relevance of code context when reading tool output. Based on this finding, we propose SWE-Pruner Pro, which prunes tool outputs directly inside the agent. Concretely, a small head turns the agent's own internal representations into a keep-or-prune label for each line, with a length-aware embedding keyed to each tool output's line count. Across two open-weight backbones and four multi-turn benchmarks, SWE-Pruner Pro saves up to 39% of prompt and completion tokens while preserving task quality, with bounded inference overhead. Notably, on MiMo-V2-Flash SWE-Pruner Pro additionally raises the SWE-Bench Verified resolve rate by +3.8% and the long-context Oolong accuracy by +2.2 points.
