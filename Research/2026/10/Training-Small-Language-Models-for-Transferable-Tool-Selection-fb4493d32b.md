---
title: "Training Small Language Models for Transferable Tool Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31483"
tags: ["Qwen3-8B", "工具选择", "强化学习"]
---

# Training Small Language Models for Transferable Tool Selection

用强化学习后训练Qwen3-8B做工具选择，在ToolBench上超过402B的Llama-4-Maverick，并可跨检索器与新工具语料迁移。

[阅读原文](https://arxiv.org/abs/2610.31483)

## 内容

arXiv:2610.31483v1 Announce Type: cross
Abstract: As LLM agents operate over corpora of more than ten thousand tools, selecting the right tool for a complex multi-step user instruction becomes a central bottleneck. Tool descriptions cannot all fit in context, and relevance-based retrievers only rank tools without knowing which are actually needed. Recent work instead leverages proprietary commercial LLMs like Claude or ChatGPT to drive a retriever, decomposing the instruction and selecting over retrieved candidates. We show that a small, open model can be trained via reinforcement learning to perform the same functionality. On ToolBench, a Qwen3-8B model post-trained with our recipe outperforms Llama-4-Maverick (402B). In addition, the trained model transfers directly to different retrievers and generalizes to new tool corpora in different domains.
