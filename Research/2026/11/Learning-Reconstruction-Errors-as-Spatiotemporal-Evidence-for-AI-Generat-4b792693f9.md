---
title: "Learning Reconstruction Errors as Spatiotemporal Evidence for AI-Generated Video Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26116"
tags: ["AI生成视频检测", "重建误差", "3D卷积"]
---

# Learning Reconstruction Errors as Spatiotemporal Evidence for AI-Generated Video Detection

提出联合优化重建器与分类器，仅用连续重建误差经3D卷积获得时空证据以检测AI生成视频。

[阅读原文](https://arxiv.org/abs/2611.26116)

## 内容

arXiv:2611.26116v1 Announce Type: new
Abstract: The proliferation of AI-generated videos has raised growing concerns about misinformation, fraud, and potential societal risks, creating an urgent need for detection. Reconstruction-error-based methods have shown strong empirical performance for AI-generated image detection by exploiting discrepancies between an input and its reconstructed version. Their extension to video detection, however, faces two challenges: (i) a fixed reconstructor is not optimized for the detection objective and may yield weak discriminative signals; and (ii) an additional raw-video feature stream is often introduced to model temporal dependencies, increasing architectural overhead. To address these challenges, we develop a detector that learns and exploits reconstruction errors as a unified source of spatiotemporal evidence. First, we jointly optimize a reconstructor and the downstream classifier to produce reconstruction errors that are more informative for detecting AI-generated videos. Second, we show that consecutive reconstruction errors alone carry temporal evidence, and thus a 3D convolution over them captures spatiotemporal evidence without a raw-video stream. Extensive experiments on over 30 existing AI-video generators demonstrate competitive performance against baselines.
