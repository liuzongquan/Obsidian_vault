---
title: "M$^\\star$: Every Task Deserves Its Own Memory Harness"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.11811"
tags: ["Mstar", "记忆程序", "代码进化"]
---

# M$^\star$: Every Task Deserves Its Own Memory Harness

提出Mstar，用反思式代码进化自动发现任务专用记忆程序，在对话、具身规划与专家推理四任务上超过基线。

[阅读原文](https://arxiv.org/abs/2604.11811)

## 内容

arXiv:2604.11811v3 Announce Type: replace-cross
Abstract: Large language model agents rely on a memory harness to write, organize, retrieve, and use past experience. A harness that works for one task often fails on another, because conversations, embodied planning, and expert reasoning require different storage and retrieval behavior. To address this limitation, we introduce Mstar, a method that automatically discovers task-optimized memory programs through reflective code evolution. Specifically, Mstar operationalizes a memory harness as an executable Python memory program that defines the Schema, Logic, and Instruction, and optimizes these components jointly. We evaluate Mstar on four tasks covering conversation, embodied planning, and specialized reasoning. Our results demonstrate that Mstar improves performance over existing baselines across all evaluated tasks. Furthermore, the evolved memory programs exhibit structurally distinct processing mechanisms for each evaluated domain. These findings suggest that every task benefits from its own memory harness, and that memory-program search provides a concrete way to discover it.
