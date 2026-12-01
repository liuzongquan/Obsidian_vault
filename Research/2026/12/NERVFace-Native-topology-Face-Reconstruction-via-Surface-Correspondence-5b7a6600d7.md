---
title: "NERVFace: Native-topology Face Reconstruction via Surface Correspondence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38891"
tags: ["NERVFace", "人脸重建", "模板拓扑"]
---

# NERVFace: Native-topology Face Reconstruction via Surface Correspondence

提出对应关系感知的生成框架，用模板拓扑与UV布局引导单图生成原生拓扑带纹理3D头部。

[阅读原文](https://arxiv.org/abs/2611.38891)

## 内容

arXiv:2611.38891v1 Announce Type: new
Abstract: Reconstructing a textured 3D head from a single portrait while preserving a predefined topology requires consistent correspondence between image observations, geometry, and appearance. We present NERVFace, a correspondence-aware generative framework that leverages a predefined template's mesh topology and UV layout to guide head geometry and texture generation. For geometry generation, we exploit the spatial guidance provided by canonical surface coordinates. To incorporate this guidance, we train a Canonical Correspondence Encoder (CCE) with dense surface-coordinate supervision. Its intermediate representations condition a rectified flow over template-cluster latents to generate a native-topology head. For texture synthesis, visible portrait colors are projected through the reconstructed mesh to form a partial UV atlas that guides generation with a UV-adapted image-editing model. A geometry-attention adapter further incorporates geometric context from the reconstructed surface, guided by the fixed correspondence between atlas regions and the template mesh. Together, these complementary forms of surface correspondence link image evidence to geometry and geometry to appearance. Experiments demonstrate accurate geometry reconstruction and high-fidelity texture generation, producing detailed and consistent textured 3D heads from single portraits.
