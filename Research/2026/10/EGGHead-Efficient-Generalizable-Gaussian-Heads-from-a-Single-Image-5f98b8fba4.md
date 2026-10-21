---
title: "EGGHead: Efficient Generalizable Gaussian Heads from a Single Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26898"
tags: ["EGGHead", "高斯泼溅", "单图人头重建"]
---

# EGGHead: Efficient Generalizable Gaussian Heads from a Single Image

提出EGGHead，用固定高斯预算的语义分区分配算法单次前向重建人头，重建质量与渲染速度优于先前单图方法。

[阅读原文](https://arxiv.org/abs/2610.26898)

## 内容

arXiv:2610.26898v1 Announce Type: new
Abstract: Creating photorealistic human heads typically involves trade-offs between representation power, efficiency, and generalizability. Traditional mesh-based solutions relying on 3DMMs generally sacrifice representation power but are efficient to render. On the other hand, NeRF-based methods improve representation power and fidelity while sacrificing efficiency. Gaussian splatting methods attempt to resolve these trade-offs by offering both high representation power and efficiency with real-time rendering. However, their efficiency nonetheless depends on the number of rasterized Gaussians, and the time needed to optimize and prepare the head (the enrollment time) is often high. In light of this, we propose EGGHead, which introduces a novel Gaussian allocation algorithm that efficiently assigns Gaussians to the head's semantic regions given a fixed Gaussian budget. Our algorithm reduces the number of Gaussians needed while minimizing the impact on representation power. EGGHead operates in a single forward pass and outperforms previous single-image face modeling methods in reconstruction quality, novel view synthesis, and rendering speeds.
