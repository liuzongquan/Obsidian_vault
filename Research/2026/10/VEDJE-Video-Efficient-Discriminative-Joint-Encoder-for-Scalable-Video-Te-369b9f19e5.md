---
title: "VEDJE: Video-Efficient Discriminative Joint Encoder for Scalable Video-Text Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11850"
tags: ["VEDJE", "视频文本检索", "特征压缩"]
---

# VEDJE: Video-Efficient Discriminative Joint Encoder for Scalable Video-Text Retrieval

VEDJE在帧内压缩特征并缓存，MSR-VTT文本检索R@1达59.8。

[阅读原文](https://arxiv.org/abs/2610.11850)

## 内容

arXiv:2610.11850v2 Announce Type: replace
Abstract: Finding the right video often requires distinguishing similar scenes in which different events occur. Joint matching improves retrieval, but processing rich video representations for each query is costly. VEDJE compresses features within sampled frames while keeping their representations separate in a reusable cache. Feature-change prediction supplies an auxiliary training signal that improves retrieval from the compressed cache without adding work at query time. On MSR-VTT, MSVD, DiDeMo, and ActivityNet, VEDJE improves R@1 over matched first-stage retrievers in both retrieval directions. On MSR-VTT, it reaches 59.8 text-to-video R@1 with a fine-tuned VideoCLIP-XL first stage. In the VideoPrism configuration, shrinking the per-video cache fourfold to 12 KiB preserves text-to-video recall within 0.2 points. These results show that accurate video search can operate on compact evidence, encoded once and reused as new queries arrive.
