---
title: "SHARPnP: Self-Supervised and Plug-and-Play Hyperspectral Super-Resolution from Real Noisy Unaligned Camera Measurements"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33032"
tags: ["SHARPnP", "高光谱超分", "自监督"]
---

# SHARPnP: Self-Supervised and Plug-and-Play Hyperspectral Super-Resolution from Real Noisy Unaligned Camera Measurements

提出SHARPnP自监督即插即用框架，从噪声未对齐RGB与快照高光谱测量重建高光谱。

[阅读原文](https://arxiv.org/abs/2611.33032)

## 内容

arXiv:2611.33032v1 Announce Type: new
Abstract: Affordable snapshot hyperspectral cameras capture spectral images in a single exposure but suffer from limited spatial resolution and sensor noise. Low-cost RGB cameras provide fine visible details to guide NIR reconstruction, but introduce spatially varying cross-camera misalignment. Supervised fusion methods require relatively large datasets of clean, high-resolution hyperspectral images, are sensitive to sensor noise, and generalize poorly across new sensors. We introduce SHARPnP, an interpretable, flexible framework coupling registration and reconstruction for RGB-guided hyperspectral super-resolution from noisy, unaligned measurements without clean references. We adapt a pretrained registration model via a cross-view loss backpropagated through a fixed plug-and-play fusion module. Temporal and recorrupted pairs enable reference-free self-supervision on noisy inputs. At test time, we calibrate cross-camera radiometry and refine alignment. Plug-and-play fusion employs sequential three-band denoising. On the REAL benchmark, SHARPnP outperforms supervised fusion baselines at $4\times$, $8\times$, and $16\times$ on clean inputs and at $4\times$ under Gaussian noise ($\sigma=5/255, 10/255$). On native RGB-HSI snapshot measurements, it reconstructs all 51 VIS-NIR bands, beyond the conventional 31-band VIS setting, without high-resolution references.
