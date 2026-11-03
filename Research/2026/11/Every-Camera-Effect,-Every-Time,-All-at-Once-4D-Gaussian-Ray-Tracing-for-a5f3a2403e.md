---
title: "Every Camera Effect, Every Time, All at Once: 4D Gaussian Ray Tracing for Physics-based Camera Effect Data Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.10759"
tags: ["4D-GRT", "高斯光线追踪", "相机效果数据"]
---

# Every Camera Effect, Every Time, All at Once: 4D Gaussian Ray Tracing for Physics-based Camera Effect Data Generation

4D-GRT用4D高斯重建动态场景并按物理相机参数重渲染，PSNR最多高3.4dB、渲染快6倍。

[阅读原文](https://arxiv.org/abs/2509.10759)

## 内容

arXiv:2509.10759v3 Announce Type: replace
Abstract: Current video diffusion models can generate recognizable camera-effect appearances but do not reliably follow specified physical parameters such as field of view, aperture, and readout time, partly because real dynamic videos with diverse and accurate camera-effect annotations are scarce. Physics-based simulation provides exact labels but suffers from a sim-to-real gap. Reconstructing real dynamic scenes offers an alternative, but Dynamic NeRF methods render too slowly, whereas rasterization-based Dynamic Gaussian Splatting cannot model the light transport required by these effects. We propose 4D Gaussian Ray Tracing (4D-GRT), a two-stage data-generation pipeline that reconstructs dynamic scenes as 4D Gaussians from multi-view pinhole videos and re-renders them with physically based camera models under specified parameters. On CamVFX-4D, our controlled benchmark of eight dynamic indoor scenes under four camera effects, 4D-GRT achieves up to 3.4 dB higher PSNR and 6 times faster rendering than MSTH. Finally, we demonstrate two downstream applications: fine-tuning a video generation model on our data to improve camera-effect control and extending our pipeline to monocular input. Project page: https://shigon255.github.io/4DGRT-project-page/.
