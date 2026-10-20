---
title: "A 3D-Driven Framework for Moving-Camera Perspective-to-360{\\deg} Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25395"
tags: ["透视转360", "3D驱动框架", "全景生成"]
---

# A 3D-Driven Framework for Moving-Camera Perspective-to-360{\deg} Video Generation

提出模块化3D驱动框架，将运动相机透视视频重建、补全并锚定到共享3D场景，实现360°视频生成。

[阅读原文](https://arxiv.org/abs/2610.25395)

## 内容

arXiv:2610.25395v1 Announce Type: new
Abstract: Turning a moving-camera perspective video into a 360{\deg} video requires more than just generating content outside the input frame: observations revealed over time must be preserved, unseen regions completed, and the resulting scene kept consistent as the camera viewpoint changes. Existing methods assign these different requirements to a single conditional video model, requiring them to be jointly learned from panoramic video data. We instead present a modular, 3D-driven framework that distributes these three responsibilities across specialized components, all connected through a shared scene representation. Input observations are reconstructed explicitly in 3D, while a pretrained panoramic image model completes unobserved content from a selected panoramic render. This generated content is lifted into the shared 3D scene, where it remains spatially anchored across camera viewpoints. Without requiring any additional panoramic-video training, our framework achieves state-of-the-art input-view fidelity, perceptual quality, and geometric consistency on a static-scene subset of the Argus evaluation set. These results support our decomposed, 3D-driven formulation as a promising alternative to direct video generation in this setting.
