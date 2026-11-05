---
title: "CrossPressor: Scalable Cross-View Fusion for Feed-Forward 3D Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06258"
tags: ["CrossPressor", "3D高斯泼溅", "跨视角融合"]
---

# CrossPressor: Scalable Cross-View Fusion for Feed-Forward 3D Gaussian Splatting

提出免训练CrossPressor用覆盖循环证据路由实现可扩展锚点融合，跨视角融合提速最高26.12倍。

[阅读原文](https://arxiv.org/abs/2611.06258)

## 内容

arXiv:2611.06258v1 Announce Type: new
Abstract: Feed-forward 3D Gaussian Splatting (3D-GS) becomes increasingly difficult to scale to long multi-view sequences. Anchor-based compression methods such as ZPressor alleviate representation growth by decoding Gaussians only from a compact set of anchor feature maps, but keeping these anchors fixed forces each one to aggregate an increasing number of support views. We identify this representation--fusion mismatch and introduce \textbf{CrossPressor}, a training-free method for scalable anchor-based fusion. CrossPressor preserves all decoder-facing anchor queries while constraining the view-growing support sequence through coverage-cycled evidence routing, distributing retained spatial evidence across support views and fusion layers while keeping all support views represented. Routing before K/V projection, together with joint context packing, further reduces support-side fusion cost without retraining. CrossPressor maintains reconstruction quality close to dense fusion while achieving up to $26.12\times$ faster cross-view fusion and $1.43\times$ end-to-end acceleration on long input sequences. Our project page is at: https://yuhsihu.github.io/CrossPressor.
