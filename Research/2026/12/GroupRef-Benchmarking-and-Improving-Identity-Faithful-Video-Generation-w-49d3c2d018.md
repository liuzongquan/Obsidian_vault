---
title: "GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41197"
tags: ["GroupRef", "多人视频生成", "身份保持"]
---

# GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References

提出GroupRefBench与GroupRef，用共享可学习锚点提升多人参考视频生成的身份保持。

[阅读原文](https://arxiv.org/abs/2611.41197)

## 内容

arXiv:2611.41197v1 Announce Type: new
Abstract: Multi-person reference-to-video generation requires preserving individual identities while assigning actions to the corresponding people. Existing benchmarks often provide limited coverage of larger groups and allow textual appearance descriptions, making it difficult to distinguish whether models derive identity cues from text or visual references. To address these gaps, we introduce GroupRefBench, a benchmark featuring 3--10 distinct people per sample with appearance-free indexed instructions and an identity-grounded protocol for decoupled evaluation. Benchmarking 20 models on GroupRefBench reveals clear scaling bottlenecks in identity preservation and person-specific action following. To support model training, we also construct GroupRef100K, a large-scale dataset pairing diverse reference images with appearance-free indexed action instructions. Based on GroupRef100K, we train GroupRef with shared learnable anchors between image-index text tokens and corresponding reference-image tokens. Experiments on GroupRefBench and OpenS2V-Eval show that GroupRef achieves promising results in identity preservation and overall score, demonstrating the potential of GroupRef100K for training multi-person reference-to-video models.
