---
title: "Finding Change in Satellite Archives from Text: How to Combine Before-and-After Images Efficiently"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.28571"
tags: ["卫星影像检索", "变化检测", "融合模块"]
---

# Finding Change in Satellite Archives from Text: How to Combine Before-and-After Images Efficiently

系统比较文本查询卫星影像变化检索的融合模块，发现两阶段搜索可降低查询成本10-15倍。

[阅读原文](https://arxiv.org/abs/2607.28571)

## 内容

arXiv:2607.28571v2 Announce Type: replace
Abstract: Operational Earth observation increasingly calls for answering queries such as ``find the image pairs where a new building appeared.'' This means searching an archive of before-and-after (bi-temporal) satellite image pairs and ranking each pair by how well it matches a natural-language description of the change. The component that performs this match, the fusion module that combines the ``before'' and ``after'' views, must be run at query time across many candidate pairs, so its speed largely sets the cost of every search. We present a controlled comparison of how to build that module. Using one fixed image encoder (a frozen CLIP model) and one training recipe for all variants, we evaluate eight designs drawn from three families: attention, state-space models (Mamba), and learned compression (our Temporal Bottleneck Fusion, TBF). Each design is tested on two benchmarks (LEVIR-CC and Dubai-CC) with ten random seeds, so the reported differences are statistically grounded. We outline three findings: first, a training-free two-stage search (a cheap difference model that shortlists candidates, followed by attention fusion that re-ranks them) matches or exceeds full-fusion recall on LEVIR-CC while cutting query cost $10$-$15\times$, with comparable R@1/R@5 on Dubai-CC; second, the linear-time scan of Mamba, attractive on paper, gives no speed benefit at the patch counts typical of vision transformers ($L{=}196$): the scan is limited by memory bandwidth, whereas attention maps cleanly onto parallel hardware; and third, compressing the fused representation (TBF) reduces parameters by $2.3\times$ and latency by $1.6\times$ for a change-only BLEU-1 cost of $0.007$, although more aggressive compression quietly discards change-relevant detail that aggregate metrics fail to reveal.
