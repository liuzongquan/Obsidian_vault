---
title: "UniFlow: Unified Multi-Scale Flow Matching for Time Series Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04825"
tags: ["UniFlow", "时间序列生成", "流匹配"]
---

# UniFlow: Unified Multi-Scale Flow Matching for Time Series Generation

用共享语义离散接口统一多尺度表示与非自回归流匹配，提升时序生成保真度并显著加快推理。

[阅读原文](https://arxiv.org/abs/2611.04825)

## 内容

arXiv:2611.04825v1 Announce Type: cross
Abstract: Real-world time series exhibit complex dynamics across multiple temporal resolutions, yet effectively incorporating multi-scale information into generative modeling remains challenging without increasing generative complexity. We propose UniFlow, a unified framework that integrates multi-scale representation learning with efficient non-autoregressive generation through a shared-semantic discrete interface. Specifically, a multi-scale tokenizer employs shared-index voting to consolidate complementary temporal information into a single public-ID sequence, while scale-specific codebooks preserve the information required for reconstruction. Building on this unified representation, we develop geometry-aware categorical flow matching, which initializes transport from learned low-rank anchors and generates public identities non-autoregressively. This design captures multi-scale temporal structure without requiring multiple generative token streams or sequential token decoding. Experiments across four benchmarks and both short- and long-term settings demonstrate improved generative fidelity, strong cross-scale consistency, and substantial inference speedups over representative autoregressive and diffusion-based baselines. Code is available at https://github.com/William-Liwei/uniflow
