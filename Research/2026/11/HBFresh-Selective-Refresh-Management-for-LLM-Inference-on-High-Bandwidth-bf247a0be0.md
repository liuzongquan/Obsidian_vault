---
title: "HBFresh: Selective Refresh Management for LLM Inference on High-Bandwidth Flash"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36929"
tags: ["HBFresh", "高带宽闪存", "读干扰"]
---

# HBFresh: Selective Refresh Management for LLM Inference on High-Bandwidth Flash

面向高带宽闪存上的LLM推理提出HBFresh，用马尔可夫模型预测空闲空间需求并决定刷新放置与回收，页编程量减少18.75%-60.6%，最差延迟从73ms降至17ms。

[阅读原文](https://arxiv.org/abs/2611.36929)

## 内容

arXiv:2611.36929v1 Announce Type: new
Abstract: High-bandwidth flash (HBF) is an emerging NAND-based memory technology that expands memory capacity next to the GPU for LLM inference. HBF holds model weights, which are written once and read many times, yet repeated reads accumulate read disturb and force refresh writes that consume program/erase endurance. Whole-block refresh rewrites still-healthy pages. Selective refresh rewrites fewer pages but leaves partially valid blocks that complicate later garbage collection (GC). Our simulation of single-level-cell (SLC) read disturb with real model weights shows that a block serves a median of 4.2x the one-million-read interval of baseline whole-block refresh before its first page needs refresh. Therefore, the refresh of healthy pages can be deferred. We present HBFresh, which uses a Markov model of per-page placement and read-disturb history to forecast future free-space demand, and jointly decides where refreshed data is placed and when GC is triggered. Simulations driven by LLM inference workloads show that HBFresh uses 18.75%-60.6% fewer page programs than the best static GC threshold at each occupancy and, at the lowest tested occupancy, lowers the worst-case inference latency from 73 ms to 17 ms.
