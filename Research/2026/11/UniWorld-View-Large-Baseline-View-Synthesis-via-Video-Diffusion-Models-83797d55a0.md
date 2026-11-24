---
title: "UniWorld-View: Large-Baseline View Synthesis via Video Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04701"
tags: ["UniView", "新视角合成", "视频扩散"]
---

# UniWorld-View: Large-Baseline View Synthesis via Video Diffusion Models

提出遮挡感知点云渲染与双分支条件机制，用视频扩散模型实现大基线新视角合成与场景生成。

[阅读原文](https://arxiv.org/abs/2608.04701)

## 内容

arXiv:2608.04701v2 Announce Type: replace
Abstract: Novel view synthesis from casually captured monocular images and videos offers a practical route to immersive content creation without dedicated multi-view capture. However, the limited viewpoint coverage of such inputs leaves scene geometry insufficiently constrained, restricting the ability of reconstruction-based methods, such as neural radiance fields (NeRF) and 3D Gaussian Splatting (3DGS), to render views far from the observed viewpoints. Generative approaches leverage learned visual priors to synthesize unobserved content, but maintaining geometric consistency and precise camera control remains challenging under large viewpoint changes. We present UniView, a unified framework for large-baseline novel view synthesis and scene generation from monocular images and videos. Central to our approach are an occlusion-aware point cloud renderer and a dual-branch conditioning mechanism. The renderer uses triple reprojection to identify and filter unreliable projections under large viewpoint changes. The conditioning mechanism integrates the resulting geometric guidance with source-view appearance within the video diffusion model, enabling precise camera control while preserving visual details and synthesizing unobserved content. To extend view synthesis to scene generation, we introduce a two-stage generation strategy that decouples viewpoint changes from temporal evolution. This strategy produces dense, synchronized multi-view videos that provide additional supervision for dynamic Gaussian Splatting, enabling more complete 4D generation from monocular observations. Extensive evaluations across static and dynamic scenes demonstrate the effectiveness of UniView in novel view synthesis and scene generation, combining precise camera control with geometric consistency and visual fidelity.
