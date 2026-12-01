---
title: "Vision Transformers Through the Looking Glass: Seeing at Pixel Resolution with Frozen Weights"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41047"
tags: ["SeeFine", "像素级ViT", "冻结权重"]
---

# Vision Transformers Through the Looking Glass: Seeing at Pixel Resolution with Frozen Weights

提出SeeFine，不训练不改权重，仅改变ViT执行方式实现像素级观察并提升分类/分割。

[阅读原文](https://arxiv.org/abs/2611.41047)

## 内容

arXiv:2611.41047v1 Announce Type: new
Abstract: Vision Transformers see an image through a coarse grid of patches, so much of the fine structure their weights have learned stays hidden in their attention, features and attributions. We introduce SeeFine, a training-free way to read a frozen ViT at pixel resolution by changing only how the network is executed. It applies the unchanged patch embedding at every pixel and connects the resulting shifted copies of the patch grid through one shared class token, whose share of attention is preserved by an analytic correction. The re- sult remains a single model with one prediction and a complete gradient graph, and needs no training data, learned upsampler or per-image optimization. SeeFine applies to supervised and self-supervised ViTs alike. With their original heads, six ImageNet classifiers gain up to 1.13 top-1 points, whereas simply reducing the patch stride degrades most of them. Beyond classification, the same frozen checkpoints consistently improve text-guided segmentation, semantic correspondence and landmark matching in 3D CT, compare favourably with training-free alternatives, and on enlarged inputs rival an upsampler trained for dense features. Looking closer does not require retraining: the detail is already in the checkpoint at hand.
