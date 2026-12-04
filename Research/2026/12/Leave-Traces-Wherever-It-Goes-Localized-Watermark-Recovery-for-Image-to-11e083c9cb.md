---
title: "Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05475"
tags: ["TRAIL", "图像到视频", "水印恢复"]
---

# Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation

提出TRAIL局部化水印框架，建模I2V变换并恢复局部水印，跨五种生成器提升比特准确率。

[阅读原文](https://arxiv.org/abs/2612.05475)

## 内容

arXiv:2612.05475v1 Announce Type: new
Abstract: Although existing image watermarking methods are robust to standard distortions, image-to-video (I2V) generation introduces object motion, viewpoint changes, and scene transitions that can progressively weaken watermark evidence across frames. This allows an adversary to exploit this degradation by discarding early frames with stronger watermark evidence and sharing only a later clip. Moreover, usable watermark signals may persist only in parts of the retained frames when the scene changes. These challenges motivate a training framework that models I2V-induced transformations for localized watermark recovery. We propose Temporal Resiliency and Adaptive Instance Localization (TRAIL), a localized watermarking framework trained with an I2V-simulated noise layer for I2V provenance tracing. The layer uses instruction-based image editing with source-preserving prompts to synthesize camera-view variations guided by an empirical I2V transformation prior and to replace backgrounds. We pair the edited images with masks reconstructed using image correspondences to provide adaptive supervision for localized watermark recovery without sampling full I2V sequences during training. Across five I2V generators, TRAIL outperforms WAM by 2.5% and 4.1% in bit accuracy under shot-transition and motion prompts, respectively.
