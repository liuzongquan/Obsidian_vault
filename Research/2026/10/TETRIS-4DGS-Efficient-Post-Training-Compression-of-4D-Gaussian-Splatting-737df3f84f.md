---
title: "TETRIS-4DGS: Efficient Post-Training Compression of 4D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14663"
tags: ["TETRIS-4DGS", "4D高斯", "后训练压缩"]
---

# TETRIS-4DGS: Efficient Post-Training Compression of 4D Gaussian Splatting

论文提出4D高斯泼溅后训练压缩框架，数秒内可达40倍以上压缩率。

[阅读原文](https://arxiv.org/abs/2610.14663)

## 内容

arXiv:2610.14663v1 Announce Type: new
Abstract: 4D Gaussian Splatting (4DGS) has emerged as a powerful dynamic scene representation, supporting real-time high quality rendering but suffers from prohibitive storage overhead. Existing methods typically attempt to solve this by treating compression as a per-scene optimization problem, limiting generalizability and applicability where low-latency compression is required. In this work, we leverage existing image and video codecs and propose a generalized post-training compression framework for 4DGS to address these issues. Specifically, we apply importance-based adaptive quantization to Gaussians according to their importance levels, effectively refining bitrate allocation while remaining fully compatible with existing codecs. To further improve compression efficiency, we utilize the statistical properties of 4DGS and propose motion- and importance-aware packing to reorganize attributes into codec-friendly 2D maps. Our approach can achieve over 40x compression rate in seconds while maintaining high quality, facilitating the practical deployment of 4DGS.
