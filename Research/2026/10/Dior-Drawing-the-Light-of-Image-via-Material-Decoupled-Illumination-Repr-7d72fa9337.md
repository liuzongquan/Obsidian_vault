---
title: "Dior: Drawing the Light of Image via Material-Decoupled Illumination Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.29925"
tags: ["Dior-Light", "光照重绘", "Lumi Map"]
---

# Dior: Drawing the Light of Image via Material-Decoupled Illumination Representation

提出材质解耦光照表示Lumi Map与手绘可控重绘方法Dior-Light，提升光照强度与色度的控制精度。

[阅读原文](https://arxiv.org/abs/2608.29925)

## 内容

arXiv:2608.29925v2 Announce Type: replace
Abstract: Controllable image relighting is an important problem in image editing, and hand-drawn scribbles provide an intuitive interface for specifying the desired illumination. However, existing methods do not establish a consistent and effective mapping between scribble inputs and relighting results, limiting their ability to control illumination intensity, chromaticity, and complex spatial distributions. We address this limitation by introducing a material-decoupled illumination representation, termed the Lumi Map, which establishes an explicit mapping between user scribbles and the resulting illumination, thereby improving both relighting accuracy and controllability. Specifically, we use a renderer to synthesize source image-Lumi Map-relit image triplets and train the model to predict the target relighting result conditioned on the Lumi Map. To mitigate the domain gap introduced by synthetic data, we further perform reconstruction training on real relighting pairs, improving the model's generalization to real-world images. Finally, we present Dior-Light, an image relighting method controlled by hand-drawn strokes. Extensive experiments demonstrate that our method outperforms existing approaches in relighting accuracy and enables effective control over illumination intensity and chromaticity on in-the-wild images.
