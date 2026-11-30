---
title: "The Graded Kilobyte: Assembling a Commodity Market for AI Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35740"
tags: ["AI推理计价", "分级千字节", "推理市场"]
---

# The Graded Kilobyte: Assembling a Commodity Market for AI Inference

提出以zstd压缩输出每KB计价和第三方评级构建AI推理商品市场的设想。

[阅读原文](https://arxiv.org/abs/2611.35740)

## 内容

arXiv:2611.35740v1 Announce Type: cross
Abstract: Today AI inference is sold in heterogeneous, hard-to-compare units that are not well aligned with buyers' incentives. It is also largely a credence good: buyers cannot reliably judge quality even after the answer arrives. We argue that solving these two problems is enough for a commodity market in AI inference to assemble itself. For measurement, we propose a meter: a price per kilobyte of zstd-compressed output, with input and reasoning unmetered. Anyone can reproduce the measurement, and padding discounts itself. The meter counts volume but never judges, because a meter that judges is a meter that can be argued with. For quality, we propose an expert: an institution that grades models and sellers through procedurally generated benchmarks with no fixed test set that can leak, live probes with known answers mixed into production traffic, and routing informed by both. On this foundation, a market assembles itself. The product is the Graded Kilobyte: output certified statistically rather than by inspection, like a tanker of tested milk, and sold in grades (100, 97, 85) that are re-marked as the frontier moves. On top of that: a live, quality-adjusted index. Forwards and full-requirements service. Then auctions, speculation, and finally an exchange whose forward curve prices the pace of AI progress. Safety is the same credence problem, worse: the public debates it without hard measurements to check. The expert publishes third-party safety measurements. Finally, this new market can inherit a century of commodity regulation rather than wait for new law.
