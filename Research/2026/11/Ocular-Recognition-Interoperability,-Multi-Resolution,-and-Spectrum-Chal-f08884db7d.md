---
title: "Ocular Recognition: Interoperability, Multi-Resolution, and Spectrum Challenges"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20219"
tags: ["眼部识别", "多分辨率", "AdaFace"]
---

# Ocular Recognition: Interoperability, Multi-Resolution, and Spectrum Challenges

基于AdaFace比较三种分辨率专用架构，发现同分辨率专精与跨分辨率互通存在权衡。

[阅读原文](https://arxiv.org/abs/2611.20219)

## 内容

arXiv:2611.20219v1 Announce Type: new
Abstract: Ocular recognition is typically developed under controlled acquisition conditions, limiting its use in semi-controlled and on-the-move scenarios. A key obstacle is the lack of representative data spanning real-world capture conditions. At a border checkpoint, for example, images may range from low-resolution visible-light periocular crops (RGB) to high-resolution near-infrared iris images (NIR). Using this heterogeneous evidence raises three questions: whether resolution-specific processing improves recognition, how to compare templates from different processing routes, and how to allocate training data across resolution specialists.
We investigate resolution-specific processing and parameter sharing using three AdaFace-based architecture families: fixed-resolution specialists; Independent Backbones with Shared Heads (IBSH); and models with resolution-specific front-ends for 40x40, 80x80, and 160x160 inputs, followed by a shared identity trunk and embedding projection. We evaluate each architecture with route-specific training subsets and with a full-pool strategy, in which every specialist uses the complete selected training set.
Results reveal a trade-off among same-resolution specialization, cross-resolution interoperability, and common-route re-extraction. Route-specific training produces distinct performance profiles across routes, whereas full-pool training makes route performance more uniform and primarily benefits the 160x160 route. Thus, adding training data does not improve all resolution routes equally.
