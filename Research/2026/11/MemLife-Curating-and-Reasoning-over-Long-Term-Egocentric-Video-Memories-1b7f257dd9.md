---
title: "MemLife: Curating and Reasoning over Long-Term Egocentric Video Memories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.40195"
tags: ["MemLife", "第一人称视频", "记忆系统"]
---

# MemLife: Curating and Reasoning over Long-Term Egocentric Video Memories

提出MemLife将长时第一人称视频构建为实体化文本记忆并用时间索引智能体检索，MemOpt进一步优化记忆写入。

[阅读原文](https://arxiv.org/abs/2609.40195)

## 内容

arXiv:2609.40195v2 Announce Type: replace-cross
Abstract: Long-term egocentric video enables personalized AI assistants to reason about daily life. However, as video histories grow to hundreds of hours spanning months or years, reprocessing raw clips for every query becomes computationally prohibitive. Memory systems offer a scalable alternative by compacting videos into text representations, but often fail on practical benchmarks: either the memory does not preserve key evidence, or the retriever fails to locate relevant entries due to retrieval competition in growing search spaces. To address these challenges, we introduce MemLife, a multimodal memory system that constructs entity-grounded, first-person text episodes and retrieves them via a time-indexed agentic reader. Without training or query-time video access, MemLife improves over the strongest training-free baseline by 4.6-12.0% across four long-horizon benchmarks. To further improve memory quality, we propose MemOpt, a reinforcement learning framework that optimizes the memory writer to produce faithful, informative, and retrievable memories. MemOpt consistently improves MemLife by 2.7-5.0% across different video and question distributions, with gains that generalize across writer and reader backbones and memory systems.
