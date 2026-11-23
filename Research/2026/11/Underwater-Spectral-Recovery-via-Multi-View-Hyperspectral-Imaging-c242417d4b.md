---
title: "Underwater Spectral Recovery via Multi-View Hyperspectral Imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27822"
tags: ["水下成像", "高光谱", "光谱恢复"]
---

# Underwater Spectral Recovery via Multi-View Hyperspectral Imaging

提出多视角高光谱水下光谱恢复框架，用低秩基表示连续光谱并联合约束辐亮度与水参数，在物理渲染数据上优于基线。

[阅读原文](https://arxiv.org/abs/2611.27822)

## 内容

arXiv:2611.27822v1 Announce Type: cross
Abstract: Underwater imaging suffers from wavelength-dependent absorption and scattering that distort scenes and obscure spectral signatures. While RGB restoration improves visual clarity, the outputs remain broadband and tied to the sensor's color space. We introduce a physically grounded framework that lifts underwater restoration to continuous spectral radiance using multi-view hyperspectral imaging. By representing continuous spectra via low-rank basis functions and leveraging multi-distance observations, our framework jointly constrains scene radiance and water parameters. We employ a robust sparse-to-dense pipeline: water parameters are estimated from consistent multi-view matches and then applied globally to invert the light transport model across the full images. Validated on physics-based synthetic data rendered via the Mitsuba 3 spectral path tracer, our method recovers physically meaningful radiance spectra and, as a downstream application, outperforms standard image restoration baselines.
