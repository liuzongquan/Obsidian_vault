---
title: "LG-FiLM: Local-Global Mixture-of-Experts Modulation for RAW-to-RGB Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25639"
tags: ["LG-FiLM", "RAW-to-RGB", "混合专家"]
---

# LG-FiLM: Local-Global Mixture-of-Experts Modulation for RAW-to-RGB Reconstruction

提出LG-FiLM在瓶颈处放置局部-全局混合仿射专家，按场景自适应调节神经ISP重建参数。

[阅读原文](https://arxiv.org/abs/2611.25639)

## 内容

arXiv:2611.25639v1 Announce Type: new
Abstract: An image signal processor does more than reconstruct an image. It also has to decide how strongly to denoise, how to balance color, and which tone curve maps the scene onto the display, and these settings depend on the scene itself, the curve that suits a backlit sky is not the one that suits an indoor portrait. Most neural ISPs learn a single fixed transformation and apply it to every scene. We instead make the adaptation an explicit part of the network. Our model, LG FiLM, keeps one shared encoder decoder and places a small mixture of affine experts at its bottleneck; the experts scales, shifts, and mixing weights are predicted from local neighborhood evidence together with a global scene descriptor. Reconstruction stays in a single shared pathway and only the processing mode is switched. We evaluate LG FiLM on three datasets, Fujifilm UltraISP, Zurich RAW to RGB, and a COCO derived benchmark built with an inverse ISP. The model reaches the best reconstruction fidelity of the compared entries on the primary benchmark and transfers to the other two.
