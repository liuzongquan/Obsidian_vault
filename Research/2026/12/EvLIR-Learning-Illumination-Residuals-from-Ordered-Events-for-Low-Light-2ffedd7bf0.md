---
title: "EvLIR: Learning Illumination Residuals from Ordered Events for Low-Light Image Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29430"
tags: ["EvLIR", "事件相机", "低光增强"]
---

# EvLIR: Learning Illumination Residuals from Ordered Events for Low-Light Image Enhancement

提出时序残差低光增强框架EvLIR，用ConvGRU编码有序事件动态并生成有界光照校正，在SDE和SDSD上多数指标最佳。

[阅读原文](https://arxiv.org/abs/2606.29430)

## 内容

arXiv:2606.29430v2 Announce Type: replace
Abstract: Low-light image enhancement is severely ill-posed when the input frame contains missing structure, severe noise, and weak local contrast. Event cameras provide asynchronous brightness-change observations with high temporal resolution, but existing methods often process event voxels as static channel stacks, without explicitly modeling their within-window temporal evolution. We propose EvLIR, a temporal-residual enhancement framework that learns illumination residuals from ordered events for low-light image enhancement. Given a low-light frame and its aligned event voxel, EvLIR preserves the ordered temporal bins of the event stream and introduces a Temporal Event Residual Module (TERM) to encode short-window event dynamics with a lightweight ConvGRU. The resulting temporal state is converted into a bounded illumination correction, which provides spatially adaptive photometric guidance for Retinex-style illumination estimation and subsequent reliability-aware image-event restoration. On SDE and SDSD indoor/outdoor benchmarks, EvLIR achieves the best result on eleven of twelve dataset-metric pairs, with average scores of 25.63 dB PSNR and 0.8271 SSIM across the four benchmarks.
