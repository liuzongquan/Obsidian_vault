---
title: "A Lightweight Differentiable Method for Real-Time Skin Rendering and Digitization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14451"
tags: ["皮肤渲染", "次表面散射", "可微渲染"]
---

# A Lightweight Differentiable Method for Real-Time Skin Rendering and Digitization

提出可微屏幕空间次表面散射框架，从单光单视角捕获估计皮肤散射参数并适配实时渲染。

[阅读原文](https://arxiv.org/abs/2611.14451)

## 内容

arXiv:2611.14451v1 Announce Type: new
Abstract: Inverse rendering for skin typically relies on offline path tracing to estimate physical properties, which fail to map directly to the approximate shaders utilized in interactive applications, such as game engines. We bridge this gap by directly estimating subsurface scattering parameters tailored for real-time rendering pipelines. We introduce a differentiable Screen-Space Subsurface Scattering (SSSS) framework that enables the joint optimization of spatially varying base textures and scattering distances. To account for local variations in skin thickness, we estimate these parameters across distinct facial regions, generating a blended profile map ready for production runtime engines. Our pipeline utilizes a low-cost, single-light, single-view capture setup designed for accessible and practical appearance acquisition. Optimization is driven by a masked loss function targeting regions where subsurface scattering effects are dominant. We validate our approach on a real-world dataset of $45$ individuals across the Monk Skin Tone Scale, ensuring demographic generalization. Furthermore, we complement this evaluation with synthetic data, a multi-light setup validating our single-light assumption, and a tilted-view configuration confirming angular consistency. Results demonstrate that our method effectively recovers scattering parameters from lightweight inputs, yielding realistic skin appearance directly compatible with standard real-time shaders.
