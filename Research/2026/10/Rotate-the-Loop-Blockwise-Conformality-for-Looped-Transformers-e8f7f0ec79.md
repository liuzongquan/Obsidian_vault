---
title: "Rotate the Loop: Blockwise Conformality for Looped Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14030"
tags: ["循环Transformer", "共形注入", "状态追踪"]
---

# Rotate the Loop: Blockwise Conformality for Looped Transformers

提出分块共形注入，将残差拆分为坐标对齐组并在组内旋转以赋予各自时间尺度，提升循环Transformer的状态追踪与语言建模表现。

[阅读原文](https://arxiv.org/abs/2610.14030)

## 内容

arXiv:2610.14030v1 Announce Type: cross
Abstract: Looped transformers reuse one shared block across many recurrent steps, so depth becomes a quantity that can be spent at runtime rather than a stack of distinct layers. Those extra steps help only if a write made on one recurrent step is still readable on later ones, and that depends on the linear map applied to the residual between recurrent steps. We show that whether the loop learns to track state is a geometric question about the form of this map, and we propose blockwise conformal injections: the residual splits into coordinate-aligned groups and rotates inside each one, so every group has its own timescale while the geometry stays exact within it. Our experiments show a performance increase on a demanding form of state tracking - last-token accuracy when the rest of the prefix is already correct - and on language modelling, where a signal written earlier has to be retrieved at the end of the sequence.
