---
title: "DualSpec: Spectral Reconstruction with Optimized Stereo Cameras"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32896"
tags: ["DualSpec", "光谱重建", "双目相机"]
---

# DualSpec: Spectral Reconstruction with Optimized Stereo Cameras

提出DualSpec联合优化双滤光片与重建网络，从双目RGB提升稠密光谱重建。

[阅读原文](https://arxiv.org/abs/2611.32896)

## 内容

arXiv:2611.32896v1 Announce Type: new
Abstract: Spectral imaging captures information that ordinary RGB sensors cannot, but dedicated spectral cameras can be expensive and bulky. Recovering dense spectra from RGB images offers an accessible alternative, but distinct spectra can produce the same camera response, generating an ambiguity that even more advanced recovery algorithms cannot always resolve. Therefore, increasing the spectral information captured at acquisition is essential. We propose DualSpec, a stereo acquisition framework that jointly optimizes two external optical filters and a reconstruction network. Each filter is placed in front of a standard RGB camera, and the two are designed to produce six responses that provide complementary information for the network. Experiments across reconstruction architectures and spectral ranges show that DualSpec reduces mean spectral angle error by 36-72% relative to a single RGB camera and by 11-29% relative to stereo pairs selected from commercial filters. Cross-dataset evaluations, including a new benchmark of spectral images captured from displaced viewpoints, show that the method generalizes and remains robust to viewpoint misalignment, while analyses of thin-film approximations support optical feasibility.
