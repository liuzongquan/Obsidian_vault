---
title: "Bottlenecked semantic compression by representation reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17412"
tags: ["ReConV", "视觉token压缩", "重建引导"]
---

# Bottlenecked semantic compression by representation reconstruction

提出重建引导的视觉token压缩框架ReConV，ImageNet上减少48% GMACs仍超越未压缩基线。

[阅读原文](https://arxiv.org/abs/2610.17412)

## 内容

arXiv:2610.17412v1 Announce Type: cross
Abstract: Vision Transformers incur high computational costs when processing long visual token sequences. Existing reduction methods typically rank tokens independently and discard those deemed unimportant or redundant. We propose a reconstruction-guided framework for visual token condensation (ReConV), which summarizes the complete visual sequence with a compact Summary Bank (SMB) and retains tokens whose information is not adequately captured by the SMB, as indicated by their reconstruction residuals. At each compression layer, a lightweight position-conditioned decoder reconstructs the current tokens, leaving shared information compressed in the SMB while explicitly preserving poorly reconstructed details. Experiments on image classification and multimodal understanding demonstrate favorable performance-efficiency trade-offs: ReConV surpasses the uncompressed baseline with 48\% fewer GMACs on ImageNet and enables reusable image-level representations for efficient multi-turn inference. Code is available at TokenDrop.
