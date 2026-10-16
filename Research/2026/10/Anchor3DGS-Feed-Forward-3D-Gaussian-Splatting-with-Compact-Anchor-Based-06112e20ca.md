---
title: "Anchor3DGS: Feed-Forward 3D Gaussian Splatting with Compact Anchor-Based Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21634"
tags: ["Anchor3DGS", "前馈3DGS", "锚点表示"]
---

# Anchor3DGS: Feed-Forward 3D Gaussian Splatting with Compact Anchor-Based Representation

论文提出Anchor3DGS，用紧凑锚点替代像素对齐预测，以更少高斯基元实现SOTA新视角合成。

[阅读原文](https://arxiv.org/abs/2610.21634)

## 内容

arXiv:2610.21634v1 Announce Type: new
Abstract: Recent feed-forward 3D Gaussian Splatting (3DGS) methods have enabled effective multi-view 3D reconstruction by predicting Gaussian primitives in a single forward pass. However, existing approaches predominantly adopt a pixel-aligned paradigm that predicts one Gaussian per input pixel, coupling the Gaussian count to the input resolution and number of views. This also leads to redundant primitives in textureless regions and insufficient coverage in geometrically complex areas. We present Anchor3DGS, a pose-free feed-forward 3DGS framework that replaces pixel-aligned prediction with a compact anchor-based representation. Guided by information entropy, our method places a set of 3D anchors in the scene, concentrating them in regions of higher visual complexity while maintaining broad spatial coverage. Each anchor performs occlusion-aware aggregation of multi-view image features, exchanges information with other anchors, and is decoded into a set of local Gaussians. A lightweight feature enhancement module further refines the coarse RGB output from Gaussian splatting and improves rendering fidelity. Extensive experiments on diverse benchmark datasets demonstrate that our Anchor3DGS achieves state-of-the-art novel view synthesis quality while only using an order of magnitude fewer Gaussian primitives.
