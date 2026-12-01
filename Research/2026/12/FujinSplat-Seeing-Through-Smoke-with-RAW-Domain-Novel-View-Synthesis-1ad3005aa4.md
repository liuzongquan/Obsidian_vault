---
title: "FujinSplat: Seeing Through Smoke with RAW-Domain Novel-View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06017"
tags: ["FujinSplat", "烟雾去除", "RAW域"]
---

# FujinSplat: Seeing Through Smoke with RAW-Domain Novel-View Synthesis

提出RAW域高斯溅射框架FujinSplat，通过预测增益场和透射率去除室内烟雾，在RealX3D上PSNR比最强非生成基线高2.80dB。

[阅读原文](https://arxiv.org/abs/2609.06017)

## 内容

arXiv:2609.06017v4 Announce Type: replace
Abstract: Novel-view synthesis through smoke must reconstruct a scene from input views in which the smoke attenuates the scene radiance and adds light scattered toward the camera. Existing dehazing and medium-aware reconstruction methods model this scattered light as a uniform airlight and attribute the spatial variation of the haze to scene depth. We analyze real indoor smoke in linear RAW domain, where pixel values are proportional to the incident light, and find that this assumption does not hold. The transmission is nearly uniform within each view, and the spatial variation of the smoke instead comes from the scattered light, which follows local light sources in both distribution and color. Its share of the recorded light is set by how brightly the smoke is lit relative to the scene. In linear RAW, this structure allows the smoke to be removed by rescaling the recorded signal rather than by synthesizing content. We therefore propose FujinSplat, a RAW-domain Gaussian splatting framework for novel-view synthesis through indoor smoke. For each view, a network predicts a low-resolution gain field that removes the scattered light and a single transmission that restores the attenuated detail. The corrected views remain physically valid linear images, and Gaussian splatting fuses them while averaging out the sensor noise that the detail restoration amplifies. The network is trained exclusively on a simulated dataset that reproduces these lighting effects. On real-world RealX3D dataset, FujinSplat achieves a novel-view PSNR of 18.88 dB and outperforms the strongest non-generative baseline by 2.80 dB. Code is available at https://i2wm.github.io/FujinSplat/.
