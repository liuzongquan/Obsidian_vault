---
title: "LOCO: Local Light-Aware Object Compositing with Spatially Varying Illumination-Augmented Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39569"
tags: ["LOCO", "物体合成", "局部光照"]
---

# LOCO: Local Light-Aware Object Compositing with Spatially Varying Illumination-Augmented Data

提出LOCO用单目视频帧作为虚拟光源生成光照增强数据，并构建LOCO-bench，提升物体合成对局部光照的适应。

[阅读原文](https://arxiv.org/abs/2611.39569)

## 内容

arXiv:2611.39569v1 Announce Type: new
Abstract: In indoor scenes, light sources and occlusions from scene geometry create spatially varying illumination, including brightness gradients, cast shadows, and local color shifts that shape how every object appears. A less explored aspect of diffusion-based object compositing is whether an inserted object can adapt to this local illumination at the desired location. The core challenge is the scarcity of large-scale training data capturing how object appearance should adapt to location-dependent illumination. We present LOCO, a data augmentation framework for LOcal light-aware object COmpositing that leverages publicly available monocular videos as illumination sources. We treat each video frame as a virtual spotlight anchored at its camera pose, so that viewpoint variation across a video yields diverse light directions. With controllable beam shape, color, and intensity, this design enables large-scale generation of training data for placement-dependent illumination on the fly. We also introduce LOCO-bench, an indoor benchmark of physically captured composites under spatially varying illumination, where the same object is placed at multiple locations within each scene. Experiments on Laval Indoor SV HDR and LOCO-bench show that LOCO outperforms prior methods in local illumination adaptation while preserving object identity.
