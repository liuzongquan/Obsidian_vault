---
title: "AtomMem: Building Simple and Effective Memory System for LLM Agents via Atomic Facts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19847"
tags: ["AtomMem", "原子事实", "长期记忆"]
---

# AtomMem: Building Simple and Effective Memory System for LLM Agents via Atomic Facts

提出原子事实记忆系统AtomMem，在LoCoMo长对话基准取得SOTA。

[阅读原文](https://arxiv.org/abs/2606.19847)

## 内容

arXiv:2606.19847v2 Announce Type: replace
Abstract: Large language models (LLMs) demonstrate strong reasoning and generation abilities, but their fixed context windows limit long-term information accumulation and reuse across multi-session interactions. Existing memory-augmented systems often construct memory in a coarse and unstable manner, relying on inefficient memory representations or unstable unconstrained updates. To address these challenges, we propose AtomMem, a long-term memory system designed for value-dense storage and stable memory evolution. AtomMem introduces a Fact Executor, which selectively extracts high value atomic facts from long form interactions to serve as highly efficient memory representations. Subsequently, AtomMem organizes these facts into hierarchical event structures and temporal profiles, capturing coherent episodic contexts and tracking dynamically evolving user attributes over time. During retrieval, the system activates an associative memory graph to connect fragmented memories. Experiments on the LoCoMo benchmark confirm that AtomMem achieves state-of-the-art performance across various reasoning tasks, offering a scalable and economically viable solution for deploying intelligent personalized agents.
