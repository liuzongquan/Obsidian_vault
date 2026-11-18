---
title: "ATS: Anti-Aliased Triangle Splatting with Exact Per-Primitive Integrals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22512"
tags: ["ATS", "三角泼溅", "抗锯齿"]
---

# ATS: Anti-Aliased Triangle Splatting with Exact Per-Primitive Integrals

给出三角泼溅窗口在像素上的精确闭式积分，实现免重训抗锯齿与保守剔除，并支持多尺度训练。

[阅读原文](https://arxiv.org/abs/2611.22512)

## 内容

arXiv:2611.22512v1 Announce Type: new
Abstract: Triangle Splatting represents scenes using semi-transparent triangles, but it evaluates each triangle at the pixel center and culls any triangle with an inradius smaller than one pixel. The former causes severe aliasing, while the latter culls most of the scene at lower resolutions. We show that the integral of the Triangle Splatting window over a pixel admits an exact closed-form solution. The angle bisectors split the triangle into three sub-triangles, in each of which the window is a power of the distance to one edge. Each piece therefore has a closed-form antiderivative, and Green's theorem reduces the integral and its gradients to one term per side of the sub-triangle clipped against the pixel. The integral over the whole triangle, which we show has a closed form, then allows conservative culling, removing only triangles that cannot meet the renderer's alpha cutoff at any pixel. This exact formulation anti-aliases existing models without retraining, exhibits less temporal aliasing than 2x2 supersampling, and enables multi-scale training, matching or outperforming supersampled training at reduced resolutions.
