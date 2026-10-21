---
title: "Offline Makes Online Better: Calibrated Cache Compression for Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28192"
tags: ["CALM", "KV缓存压缩", "视频生成"]
---

# Offline Makes Online Better: Calibrated Cache Compression for Video Generation

提出CALM，用离线校准得到的层-头风险图配合动态规划分配token合并比例，在同等显存下相较均匀合并在三个自回归视频模型上将LPIPS降低约21%。

[阅读原文](https://arxiv.org/abs/2610.28192)

## 内容

arXiv:2610.28192v1 Announce Type: cross
Abstract: Token merging is an effective approach to reducing KV-cache memory consumption in autoregressive video generation by clustering temporally redundant tokens and retaining only a small set of representatives. Existing methods, however, typically apply a uniform merging ratio across all attention layers and heads. We observe that different layers and heads exhibit substantially different yet jointly correlated sensitivities to token merging, and that these sensitivity patterns remain consistent across prompts. Based on this observation, we introduce CALM, a Calibrated Allocation for Layer-Head Merging that uses offline calibration to improve online cache compression. Exhaustively evaluating all possible layer-head allocations is prohibitively expensive. To enable efficient calibration, we show that attention-output error strongly correlates with end-to-end video quality and can therefore serve as a lightweight proxy for allocation risk assessment. We evaluate different allocation strategies using this proxy and construct a fixed layer-head risk map offline. Given a cache budget at inference time, CALM uses dynamic programming to determine the best allocation of merging ratios. Experiments across three different autoregressive video models demonstrate that CALM consistently outperforms uniform token merging under the same memory budget, by reducing the LPIPS to original videos by around 21% with higher video-quality scores.
