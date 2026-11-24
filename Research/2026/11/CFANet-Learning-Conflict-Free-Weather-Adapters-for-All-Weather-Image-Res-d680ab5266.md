---
title: "CFANet: Learning Conflict-Free Weather Adapters for All-Weather Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29257"
tags: ["CFANet", "全天气复原", "适配器"]
---

# CFANet: Learning Conflict-Free Weather Adapters for All-Weather Image Restoration

提出CFANet以天气混合路由与共享-私有适配器处理复合恶劣天气图像复原，并加自然色彩校准。

[阅读原文](https://arxiv.org/abs/2611.29257)

## 内容

arXiv:2611.29257v1 Announce Type: new
Abstract: All-weather image restoration aims to recover clean images from diverse weather degradations such as rain, haze, and snow. Most existing all-in-one methods handle different weather types with a unified network or rely on single-label weather modeling. However, real-world adverse weather is often compositional, where multiple known weather primitives may coexist in a single image. To this end, we propose Conflict-Free Adapter Network (CFANet) for open-compositional all-weather image restoration. CFANet first employs a Weather Mixture Router (WMR) to predict non-exclusive composition weights for rain, haze, and snow from shallow features. Guided by these weights, a Shared-Private Weather Adapter (SPWA) dynamically composes a common adapter with weather-private adapters inside each Conflict-Free Adapter Block, preserving shared restoration capability while providing weather-specific residual adaptation. Moreover, a lightweight Natural Color Adapter (NCA) performs constrained color calibration to improve color fidelity and visual naturalness. Extensive experiments demonstrate that the proposed method achieves competitive adverse weather image restoration performance and benefits downstream visual tasks. Our code is available at https://github.com/wenchao-tech/CFANet-main
