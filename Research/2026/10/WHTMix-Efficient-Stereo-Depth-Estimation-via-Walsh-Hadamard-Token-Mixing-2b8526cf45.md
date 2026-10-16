---
title: "WHTMix: Efficient Stereo Depth Estimation via Walsh-Hadamard Token Mixing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.25234"
tags: ["WHTMix", "立体深度", "令牌混合"]
---

# WHTMix: Efficient Stereo Depth Estimation via Walsh-Hadamard Token Mixing

提出WHTMix，用Walsh-Hadamard令牌混合替代立体Transformer全局自注意力，计算降2.46倍。

[阅读原文](https://arxiv.org/abs/2607.25234)

## 内容

arXiv:2607.25234v3 Announce Type: replace
Abstract: Stereo depth estimation for driving, robotics and augmented reality must run at high resolution under tight latency budgets, yet in transformer-based matchers the global self-attention that aggregates scene context grows quadratically with the number of pixels and comes to dominate runtime. We show that the joint self-attention stage of a stereo transformer, whose role is to spread context across both views, can be replaced by a data-independent Walsh-Hadamard token mixer that mixes tokens globally in the transform domain at log-linear cost, while the data-dependent cross-attention that performs left-right correspondence is retained. On synthetic driving data the mixer matches the attention baseline in end-point error while reducing model compute by a factor of 2.46 and single-image inference latency by a factor of 2.65. A complexity analysis shows the benefit is governed by the ratio of sequence length to channel width, which explains why high-resolution stereo matching is a particularly favorable setting and why classification transformers are not; we confirm this token-to-channel scaling on non-stereo long-sequence benchmarks. Furthermore, we introduce a hybrid log-disparity loss function designed to up-weight small-disparity pixels corresponding to long-range objects. This approach reduces the error on distant objects without incurring any additional computational overhead.
