---
title: "SnakeTranslate: Weakly Supervised Policy Learning from Offline Parallel Text for Simultaneous Translation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28055"
tags: ["SnakeTranslate", "同声传译", "策略学习"]
---

# SnakeTranslate: Weakly Supervised Policy Learning from Offline Parallel Text for Simultaneous Translation

提出SnakeTranslate，从离线平行文本弱监督学习前缀翻译与读写决策，改善质量-延迟权衡。

[阅读原文](https://arxiv.org/abs/2611.28055)

## 内容

arXiv:2611.28055v1 Announce Type: cross
Abstract: Adaptive simultaneous translation requires reliable prefix translation and timely READ/WRITE decisions, but ordinary parallel corpora provide no action annotations. We present SnakeTranslate, which adapts loss-derived alignment to sampled causal histories for jointly learning both capabilities. The framework supports supervised fine-tuning (SFT) on parallel text and on-policy distillation (OPD) with reverse Kullback--Leibler (KL) divergence on student-generated translations. At inference, source and target tokens form one append-only interleaved history, enabling incremental decoding with cache reuse. On FLEURS, NTREX128, and WMT24++, our 4B model improves quality--latency trade-offs over streaming policies applied to the same offline-tuned backbone, with further gains from OPD. It also compares favorably with larger translation models at low and moderate latency, while higher-latency quality gaps remain on WMT24++.
