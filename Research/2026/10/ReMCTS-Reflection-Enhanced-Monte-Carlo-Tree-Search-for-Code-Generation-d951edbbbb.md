---
title: "ReMCTS: Reflection-Enhanced Monte Carlo Tree Search for Code Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.34717"
tags: ["ReMCTS", "代码生成", "MCTS"]
---

# ReMCTS: Reflection-Enhanced Monte Carlo Tree Search for Code Generation

提出记忆增强MCTS框架ReMCTS用于代码生成，在HumanEval和MBPP上多数组合优于直接生成。

[阅读原文](https://arxiv.org/abs/2609.34717)

## 内容

arXiv:2609.34717v2 Announce Type: replace
Abstract: Open-weight large language models (LLMs) can generate function-level programs from natural-language prompts, but plausible candidates still fail on hidden semantics and repeat mistakes across repair attempts. We present ReMCTS, an execution-grounded, memory-augmented, LLM-guided MCTS-style search framework. It organizes program candidates as tree states, retains branch-local debugging context, retrieves failure experience across branches, and distinguishes failed checks from unavailable evidence. On HumanEval and MBPP-Sanitized, visible-test ReMCTS improves over direct generation in 8 of 10 model-dataset pairs under held-out evaluation, whereas proxy-only search is less stable. Controlled tree-search, sampling, repair, and memory ablations characterize the source and limits of these gains. A 30-task HumanEval-X C++ pilot further demonstrates compatibility with compiler-backed execution, but does not constitute a broad multilingual evaluation.
