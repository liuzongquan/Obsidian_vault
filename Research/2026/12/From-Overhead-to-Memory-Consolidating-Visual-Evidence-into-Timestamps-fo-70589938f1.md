---
title: "From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41777"
tags: ["CoverFold", "时间戳压缩", "流式视频LLM"]
---

# From Overhead to Memory: Consolidating Visual Evidence into Timestamps for Temporal-Aware Token Compression in Streaming Video LLMs

提出CoverFold与时间戳证据固化模块，12.5%保留率下mIoU提升9.03，一小时流仅需14.44GiB显存。

[阅读原文](https://arxiv.org/abs/2611.41777)

## 内容

arXiv:2611.41777v1 Announce Type: new
Abstract: Streaming video Large Language Models (LLMs) attend to growing visual histories, increasing Key--Value (KV) cache and per-frame attention cost with video length and threatening real-time processing. Recent video LLMs introduce textual timestamps, which improve temporal grounding but further strain the token budget. Existing pruning retains selected visual tokens from each frame, discarding evidence while leaving timestamps underused as memory. We instead view compression as evidence consolidation: discarded visual information should survive in retained visual tokens and timestamps, without training or additional long-term KV-cache positions. To make retained visual tokens effective evidence carriers, we propose CoverFold, a causal pruner that protects temporal changes, selects representatives spanning diverse visual content, and folds similar discarded features into them. To preserve fine details folding may obscure, we further introduce Timestamp Evidence Consolidation (TEC), a plug-and-play module that exploits the frozen LLM's existing timestamp-attention pathway to transfer original dropped-token evidence into timestamps before eviction. Together with CoverFold, it improves Charades-STA mIoU by 9.03 over NovaCov at 12.5% retention, reaching 94.7% of unpruned accuracy, with 6.7% extra per-step latency at one hour. Our full approach achieves 4.6X faster per-frame processing than unpruned inference at 10 minutes and supports hour-long streams with only 14.44 GiB of GPU memory. Code will be released at https://github.com/JiaqiLi404/TEC.
