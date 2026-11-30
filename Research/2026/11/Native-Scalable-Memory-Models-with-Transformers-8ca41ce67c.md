---
title: "Native Scalable Memory Models with Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37432"
tags: ["Memory Transformer", "视觉记忆", "可扩展容量"]
---

# Native Scalable Memory Models with Transformers

提出Memory Transformer，用分层递归记忆为视觉Transformer增加可独立扩展的记忆容量。

[阅读原文](https://arxiv.org/abs/2611.37432)

## 内容

arXiv:2611.37432v1 Announce Type: new
Abstract: We introduce Memory Transformer (MeT), a novel method for native visual memory modeling that opens a new scaling dimension for vision Transformers. Its hierarchical memory maintains recurrent states updated from spatial features and returned through residual readouts, making persistent context an intrinsic part of the representation hierarchy. A separate hidden-state width controls memory capacity independently of backbone width and depth, while the retained state remains bounded as the input sequence grows. MeT reveals two complementary scaling trends: increasing memory capacity consistently improves accuracy at a fixed spatial backbone, and larger models deliver further gains at matched memory widths. Studies spanning three model sizes and fifteen capacity configurations demonstrate these gains with compact states and low computational overhead relative to same-size ViTs; per-frame latency remains nearly unchanged during memory scaling. On THUMOS14 and SSv2, MeT-Large outperforms state-of-the-art methods in accuracy, improving mAP and Top-1 accuracy over same-size ViTs by 6.69 and 26.91, respectively, with comparable parameter counts, GFLOPs, and GPU peak. Compared with TRecViT-Large, MeT-Large uses 92.7% less persistent state and provides approximately 3.0$\times$ faster causal framewise inference. MeT establishes native visual memory as an independently scalable architectural resource, opening a direct route to stronger visual models. Project page at https://hustvl.github.io/MeT.
