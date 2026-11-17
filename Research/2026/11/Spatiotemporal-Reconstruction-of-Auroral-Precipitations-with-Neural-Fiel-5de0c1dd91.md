---
title: "Spatiotemporal Reconstruction of Auroral Precipitations with Neural Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19757"
tags: ["极光沉淀", "神经场", "时空重建"]
---

# Spatiotemporal Reconstruction of Auroral Precipitations with Neural Fields

用时间条件神经场建模动态极光电子沉降场，从多视角相机图像重建时空一致的沉降分布。

[阅读原文](https://arxiv.org/abs/2611.19757)

## 内容

arXiv:2611.19757v1 Announce Type: new
Abstract: Auroras provide remote optical observations of energetic electrons precipitating into the upper atmosphere, and whose energy distribution encodes key information about large scale magnetospheric processes. Recovering the underlying electron precipitation field from ground-based camera images of auroras remains a challenging inverse problem. Existing auroral tomography techniques are often limited to simplified static settings, discrete spatial and energy grids, or strong assumptions on the electron energy spectrum. We propose to model the dynamic auroral electron precipitation field via a temporally conditioned neural network. The state of the precipitation field at each frame is represented by a per-frame latent code driven by learned discrete dynamics. A shared decoder maps horizontal positions and latent states to electron energy spectra. The predicted flux is converted to multi-wavelength volume emission rates and rendered into camera images accounting for delayed emissions. We evaluate the method on synthetic dynamic auroral sequences and real multi-view auroral videos, showing that the proposed representation produces temporally coherent precipitation reconstructions and image projections consistent with the observations.
