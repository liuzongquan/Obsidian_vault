---
title: "MemTrace: Tracing and Attributing Errors in Large Language Model Memory Systems"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.28732"
tags: ["MemTrace", "记忆错误归因", "MemTraceBench"]
---

# MemTrace: Tracing and Attributing Errors in Large Language Model Memory Systems

提出MemTrace框架与MemTraceBench，把记忆管线转为可执行演化图定位错误根因，闭环优化提升端任务性能7.62个百分点。

[阅读原文](https://arxiv.org/abs/2605.28732)

## 内容

arXiv:2605.28732v4 Announce Type: replace-cross
Abstract: Memory is essential for enabling large language models to support long-horizon reasoning, yet existing memory systems remain unreliable and difficult to debug. Tracing memory's dynamic evolution is crucial to understand how information is synthesized, propagated, or corrupted over time. In this work, we study the new problem of error tracing and attribution in LLM memory systems. We propose a novel framework that transforms memory pipelines into executable memory evolution graphs, enabling fine-grained tracing of operational information flow. We then construct MemTraceBench, a benchmark collected from representative memory systems such as Long-Context, RAG, Mem0, and EverMemOS, to systematically study memory failure modes. We further introduce an automatic attribution method that iteratively traces operation subgraphs to pinpoint the root cause of any failed case. Our analysis reveals that memory failures are systematic, stemming from operation-level issues like information loss and retrieval misalignment. Crucially, we leverage these fine-grained attribution signals to guide downstream prompt optimization, establishing a closed-loop system that automatically corrects faults and boosts end-task performance by up to 7.62 percentage points. Code has ben released at https://github.com/zjunlp/MemTrace.
