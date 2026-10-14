---
title: "Propose, Verify, Commit: Evidence-Grounded Memory for Long-Horizon Multi-Actor Conversations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.23465"
tags: ["长时记忆", "EGMEMORY", "多参与者对话"]
---

# Propose, Verify, Commit: Evidence-Grounded Memory for Long-Horizon Multi-Actor Conversations

提出EGMEMORY证据链记忆框架，GroupMemBench达68.2%，超最强基线22.7个点。

[阅读原文](https://arxiv.org/abs/2609.23465)

## 内容

arXiv:2609.23465v2 Announce Type: replace-cross
Abstract: Memory enables language model agents to use information beyond their context windows, but maintaining and accessing this information reliably remains difficult. Long-horizon conversational memory is especially challenging in multi-actor settings, where relevant evidence is distributed across participants and contexts, and previously established information may later be revised. We introduce EGMEMORY, a training-free agentic memory framework centered on evidence chains that preserve message-level evidence and provenance while tracking active states and their revision histories. At write time, adaptive memory inspection and an evidence-grounded propose-verify-commit protocol govern state updates. At read time, adaptive evidence navigation iteratively identifies the state and supporting evidence required for a query, using conversational structure to narrow the search space and lexical-semantic relevance to rank candidates. The system operates through prompting and tool use without memory-specific policy training. EGMEMORY achieves 68.2% on GroupMemBench and 77.9% on EverMemBench, outperforming the strongest evaluated baselines by 22.7 and 21.4 percentage points, respectively. It further reaches 73.6% on the dyadic LoCoMo benchmark, supporting its applicability beyond multi-actor conversations.
