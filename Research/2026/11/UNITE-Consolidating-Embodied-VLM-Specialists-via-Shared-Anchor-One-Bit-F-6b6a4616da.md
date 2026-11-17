---
title: "UNITE: Consolidating Embodied VLM Specialists via Shared-Anchor One-Bit Factorization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20767"
tags: ["UNITE", "Qwen3-VL", "一比特分解"]
---

# UNITE: Consolidating Embodied VLM Specialists via Shared-Anchor One-Bit Factorization

将四个Qwen3-VL-8B具身专家合并为共享锚点一比特因子化MoE，20.3GB存储，22项基准平均性能接近原专家。

[阅读原文](https://arxiv.org/abs/2611.20767)

## 内容

arXiv:2611.20767v1 Announce Type: cross
Abstract: Embodied capabilities such as visual grounding, spatial reasoning, navigation, and driving understanding are often developed in separate vision-language specialists fine-tuned from a common pretrained model.Deploying the specialists separately multiplies storage, whereas merging them into one dense model forces conflicting task updates to share parameters and loses part of each specialist's expertise.We introduce UNITE, a framework that consolidates such specialists into a compact shared-backbone mixture of experts. UNITE keeps the feed-forward block of each specialist as a routable expert and represents the expert bank through a shared-anchor one-bit factorization: a shared floating-point anchor plus expert-specific, row-scaled binary deviations.The anchor is optimized jointly with the scales and signs through closed-form alternating updates, using only source weights and no calibration data.Router adaptation then adjusts token-level expert selection with the backbone and experts frozen, updating fewer than $0.6$M parameters ($<0.01\%$ of the $8.8$B active parameters). Built from four Qwen3-VL-8B specialists, the complete UNITE model occupies $20.3$ GB, $1.16\times$ the storage of one dense specialist and $59.6\%$ below the uncompressed MoE. Across $22$ benchmarks and R2R Val-Unseen, UNITE matches six static merging methods in mean retention of best-specialist performance, leads all of them on Scan2Cap, ScanQA, and all four navigation metrics, and surpasses every source specialist on all five 3D scene understanding benchmarks (up to $+19.1$ on Scan2Cap) and on R2R navigation. Relative to the uncompressed MoE, factorization is nearly lossless on $21$ of $22$ benchmarks; the exception is VSI-Bench, where frame-count experiments suggest impaired use of cross-frame evidence.UNITE thus consolidates complementary embodied capabilities near single-model storage.
