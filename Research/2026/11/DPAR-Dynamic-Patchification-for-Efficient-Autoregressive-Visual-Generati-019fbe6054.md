---
title: "DPAR: Dynamic Patchification for Efficient Autoregressive Visual Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.21867"
tags: ["DPAR", "动态分块", "自回归生成"]
---

# DPAR: Dynamic Patchification for Efficient Autoregressive Visual Generation

提出用下一词预测熵指导动态分块的自回归图像生成DPAR，token数减少约2倍、训练FLOPs降40.4%。

[阅读原文](https://arxiv.org/abs/2512.21867)

## 内容

arXiv:2512.21867v2 Announce Type: replace
Abstract: Decoder-only autoregressive image generation typically relies on fixed-length tokenization schemes whose token counts grow quadratically with resolution, substantially increasing the computational and memory demands of attention. We present DPAR, a novel decoder-only autoregressive model that dynamically aggregates image tokens into a variable number of patches for efficient image generation. Our work is the first to demonstrate that next-token prediction entropy from a lightweight and unsupervised autoregressive model provides a reliable criterion for merging tokens into larger patches based on information content. DPAR makes minimal modifications to the standard decoder architecture, ensuring compatibility with multimodal generation frameworks and allocating more compute to the generation of high-information image regions. Further, we demonstrate that training with dynamically sized patches yields representations that are robust to patch boundaries, allowing DPAR to scale to larger patch sizes at inference. DPAR reduces token count by 1.81x and 2.06x on ImageNet 256 and 384 generation resolution, respectively, leading to a reduction of up to 40.4% FLOPs in training costs. Further, our method exhibits faster convergence and improves FID by up to 29.6% relative to baseline models.
