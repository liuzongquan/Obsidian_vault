---
title: "Reasoning with Context Management and External Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24187"
tags: ["RCMEM", "外部记忆", "上下文管理"]
---

# Reasoning with Context Management and External Memory

提出RCMEM为推理模型扩展外部记忆，减少重复中间步骤计算，在0.4M-25M参数小模型与GPT-2上验证。

[阅读原文](https://arxiv.org/abs/2610.24187)

## 内容

arXiv:2610.24187v1 Announce Type: new
Abstract: Reasoning models maintain information about the status of their reasoning process through in-context memory. Complex problems require larger context windows and memory requirements. In this scenario, context management without caching risks discarding useful information for reasoning. We propose RCMEM, an approach that extends context management with an external memory to maintain additional information without burdening the reasoning model with additional context. RCMEM significantly reduces computation time on problems that require repeated computation of intermediate steps, while achieving better performance on complex problems. We demonstrate our approach on a few mathematics problems using model sizes ranging from 0.4 to 25 million parameters, and GPT-2.
