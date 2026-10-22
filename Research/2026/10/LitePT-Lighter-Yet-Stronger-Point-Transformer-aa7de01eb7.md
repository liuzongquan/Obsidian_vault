---
title: "LitePT: Lighter Yet Stronger Point Transformer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.13689"
tags: ["LitePT", "点云Transformer", "PointROPE"]
---

# LitePT: Lighter Yet Stronger Point Transformer

在浅层用卷积、在深层用注意力构建点云骨干，参数减少3.6倍、速度提升2倍且精度不降。

[阅读原文](https://arxiv.org/abs/2512.13689)

## 内容

arXiv:2512.13689v3 Announce Type: replace
Abstract: Modern neural architectures for 3D point cloud processing contain both convolutional layers and attention blocks, but the best way to assemble them remains unclear. We analyse the role of different computational blocks in 3D point cloud networks and find an intuitive behaviour: convolution is adequate to extract low-level geometry at high-resolution in early layers, where attention is expensive without bringing any benefits; attention captures high-level semantics and context in low-resolution, deep layers more efficiently, where convolution inflates the parameter count. Guided by this design principle, we propose a new, improved 3D point cloud backbone that employs convolutions in early stages and switches to attention for deeper layers. To avoid the loss of spatial layout information when discarding redundant convolution layers, we introduce a novel, parameter-free 3D positional encoding, PointROPE. The resulting LitePT model has $3.6\times$ fewer parameters, runs $2\times$ faster, and uses $2\times$ less memory than the state-of-the-art Point Transformer V3, but nonetheless matches or outperforms it on a range of tasks and datasets. Code and models are available at: https://github.com/prs-eth/LitePT.
