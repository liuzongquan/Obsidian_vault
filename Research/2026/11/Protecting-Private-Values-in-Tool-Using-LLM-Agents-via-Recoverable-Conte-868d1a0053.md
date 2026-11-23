---
title: "Protecting Private Values in Tool-Using LLM Agents via Recoverable Context Projection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.15011"
tags: ["TVM", "隐私保护", "工具智能体"]
---

# Protecting Private Values in Tool-Using LLM Agents via Recoverable Context Projection

提出TVM运行时，用可恢复上下文投影保护工具智能体中的私有值。

[阅读原文](https://arxiv.org/abs/2609.15011)

## 内容

arXiv:2609.15011v2 Announce Type: replace
Abstract: Memory-augmented and tool-using agents may expose exact private values when a remote LLM processes retrieved memory, tool actions, and observations. One-way masking limits initial exposure but removes values needed for trusted execution and may allow them to reappear in later observations. We propose Trustworthy Virtual Memory (TVM), a closed-loop runtime that exposes only projected context to the remote model, resolves exact values locally for trusted execution, and reprojects subsequent observations. We study whole-field and structure-preserving span-level projection, using a trusted local model to predict protected spans without access to the evaluation manifest. Experiments show that span-level projection preserves task-relevant structure, while recovery is necessary to turn protected reasoning into executable utility with low measured exposure.
