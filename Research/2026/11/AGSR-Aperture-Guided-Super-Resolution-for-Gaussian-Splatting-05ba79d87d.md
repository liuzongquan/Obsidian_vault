---
title: "AGSR: Aperture-Guided Super-Resolution for Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25934"
tags: ["AGSR", "高斯泼溅", "超分辨率"]
---

# AGSR: Aperture-Guided Super-Resolution for Gaussian Splatting

提出AGSR在推理期收缩投影协方差并融合多孔径渲染，为预训练3DGS提供轻量超分插件。

[阅读原文](https://arxiv.org/abs/2611.25934)

## 内容

arXiv:2611.25934v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) enables real-time novel view synthesis, but Gaussian rasterization attenuates fine-scale scene structure through the projected covariance of each primitive. We show that contracting these projected covariances at inference time can mitigate the effective bandwidth limitation induced by finite Gaussian footprints, motivating a multi-aperture rendering framework for super-resolution.
Based on this insight, we propose AGSR (Aperture-Guided Super-Resolution), a lightweight inference-time framework that progressively fuses multi-aperture renderings using uncertainty-guided feature aggregation and geometric conditioning from transmittance and depth cues. AGSR operates as a plug-in enhancement for pre-trained 3DGS models.
Experiments on the Mip-NeRF 360 benchmark show that AGSR outperforms lightweight image-space super-resolution baselines, with gains increasing as the underlying Gaussian representation deteriorates. The results provide evidence that covariance contraction exposes bandwidth-sensitive structural cues attenuated by native Gaussian rasterization. AGSR achieves these improvements while maintaining real-time performance with up to 139k parameters.
