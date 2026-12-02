---
title: "Beyond Missing Information: Contamination Control and Cross-State Calibration for Missing-Modality RGB-IR Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01770"
tags: ["RGB-IR检测", "缺失模态", "MAR"]
---

# Beyond Missing Information: Contamination Control and Cross-State Calibration for Missing-Modality RGB-IR Object Detection

提出含模态感知路由与跨状态校准的统一框架，缓解RGB-IR检测在模态缺失时的性能下降。

[阅读原文](https://arxiv.org/abs/2612.01770)

## 内容

arXiv:2612.01770v1 Announce Type: new
Abstract: RGB-infrared (RGB-IR) object detectors typically assume that both modalities remain continuously available at inference time, an assumption that is often violated in complex real-world environments. Beyond the inevitable loss of information, modality absence may also disrupt the internal feature processing of existing fusion architectures. Our analysis identifies two sources of degradation: zero-input-induced feature contamination and state-dependent representations that are poorly compatible with a shared detection head. To address these issues, we propose a unified missing-modality RGB-IR detection framework comprising Modality-Aware Routing (MAR), State-conditioned Distribution Calibration (SDC), and Cross-state Semantic Constraint (CSC). MAR prevents invalid features from entering the fused representation. SDC improves the statistical compatibility of different modality states, while CSC regularizes their cross-state semantic consistency. We further establish a unified evaluation protocol and benchmark ten representative RGB-IR detectors under joint, RGB-only, IR-only, and mixed-state inference on LLVIP and M3FD. The results expose the limited robustness of existing fusion methods and demonstrate that our framework substantially improves missing-modality performance while maintaining competitive complete-modality accuracy.
