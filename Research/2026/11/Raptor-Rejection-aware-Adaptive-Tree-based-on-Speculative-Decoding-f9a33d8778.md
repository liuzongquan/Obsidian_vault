---
title: "Raptor: Rejection-aware Adaptive Tree based on Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25436"
tags: ["Raptor", "推测解码", "VLM加速"]
---

# Raptor: Rejection-aware Adaptive Tree based on Speculative Decoding

提出Raptor，用拒绝反馈自适应调节树深度、分支宽度与草稿预算，VLM解码平均加速最高2.39倍。

[阅读原文](https://arxiv.org/abs/2611.25436)

## 内容

arXiv:2611.25436v1 Announce Type: cross
Abstract: Tree-structured speculative decoding accelerates vision-language models (VLMs) by verifying multiple candidate continuations in parallel. However, long visual contexts increase the cost of speculative computation, making candidate coverage and redundant expansion important considerations beyond tree topology adaptation. We propose Raptor, a training-free framework that uses rejection feedback to jointly regulate candidate coverage and drafting effort. Our key insight is that acceptance length alone cannot distinguish insufficient candidate coverage from excessive deep expansion, and these conditions require different allocation decisions. Raptor therefore extracts complementary rejection-aware signals to characterize speculative progress, frontier coverage, and redundant expansion. These signals jointly guide bounded, momentum-smoothed updates of tree depth, branching width, and drafting budget, together with execution control that limits unnecessary drafting and progressively restores expansion when appropriate. Extensive experiments with two VLMs across seven multimodal benchmarks demonstrate the effectiveness of Raptor, achieving up to 2.39x average speedup over autoregressive decoding.
