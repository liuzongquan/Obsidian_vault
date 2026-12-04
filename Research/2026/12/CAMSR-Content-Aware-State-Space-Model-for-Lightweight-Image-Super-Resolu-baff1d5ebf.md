---
title: "CAMSR: Content-Aware State Space Model for Lightweight Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04965"
tags: ["Mamba超分", "内容感知", "轻量化"]
---

# CAMSR: Content-Aware State Space Model for Lightweight Image Super-Resolution

CAMSR用内容感知序列生成器与非因果状态空间方程替代多方向扫描，以更少参数实现更优超分。

[阅读原文](https://arxiv.org/abs/2612.04965)

## 内容

arXiv:2612.04965v1 Announce Type: new
Abstract: Mamba has demonstrated significant potential in image super-resolution due to its linear computational complexity and excellent long-range modeling capabilities. Existing studies typically employ multi-directional scanning to overcome Mamba's inherent causal constraints, enhancing spatial relationship modeling. However, multi-directional scanning significantly increases computational overhead, undermining Mamba's advantage in terms of computational complexity. In this work, we conduct a systematic analysis of multi-directional scanning schemes through LAM visualization results and quantitative metric evaluation. Then, we propose CAMSR, a non-causal lightweight super-resolution model based on Mamba that achieves similar content perception. Specifically, it uses a content-aware sequence generator to cluster content-similar feature tokens and generate a reordered sequence of similar feature clusters. Subsequently, a content-aware state-space equation facilitates long-range pixel interactions and captures global context through prompt learning. Finally, spatial and channel-level attention mechanisms further refine features, achieving an effective balance between reconstruction quality and computational complexity. The experimental results demonstrate that our approach achieves superior performance compared with state-of-the-art methods while using fewer parameters. The code is available at https://github.com/nathan66666/CAMSR.git.
