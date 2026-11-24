---
title: "SeqFold: Timestamp-Addressable Compressed States for User Action Sequence Backbones"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13704"
tags: ["SeqFold", "压缩状态", "用户序列建模"]
---

# SeqFold: Timestamp-Addressable Compressed States for User Action Sequence Backbones

提出压缩状态接口SeqFold，用多通道融合、时间衰减与无查找量化导出时间戳可寻址用户状态，存储降低3400倍。

[阅读原文](https://arxiv.org/abs/2611.13704)

## 内容

arXiv:2611.13704v2 Announce Type: replace
Abstract: Existing sequential user modeling methods mainly focus on improving the backbone encoder or learning task-specific user representations for a single prediction objective. We instead study how to export the multi-layer user states of a frozen long-history backbone as compact, timestamp-addressable representations for downstream training backfill and serving. In this setting, the user state at a given timestamp summarizes the user's actions before that time, so downstream systems need only the state aligned to each target timestamp rather than the full hidden-state timeline. To this end, we present \texttt{SeqFold}, a compressed-state interface that combines learned multi-channel fusion, channel-specific temporal decay, and Lookup-Free Quantization (LFQ) to produce compact discrete codes from frozen backbone states. Task-specific decoders then map these shared codes into flexible embedding spaces for downstream models. To make timestamp-addressable export practical at scale, we further develop a fused streaming implementation that updates the fusion recurrence after every action while materializing states only at target timestamps. On large-scale proprietary datasets, SeqFold reduces per-state representation storage by $3{,}400\times$ while preserving most of the downstream ranking performance of the uncompressed model, showing that SeqFold is an effective interface for reusing long-history sequence backbones in downstream models.
