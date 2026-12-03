---
title: "Closer from Afar: Tackling Texture Smearing in Realistic Portrait Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04102"
tags: ["CloserFace", "人脸复原", "一步扩散"]
---

# Closer from Afar: Tackling Texture Smearing in Realistic Portrait Restoration

CloserFace以一步扩散加双粒度视觉引导做盲人脸复原，并构建手机长焦实拍配对测试集AfarFace。

[阅读原文](https://arxiv.org/abs/2612.04102)

## 内容

arXiv:2612.04102v1 Announce Type: new
Abstract: To improve visual quality, degraded face images often undergo restoration before reaching users. These operations can reduce visible noise and blur but may leave missing details or introduce texture smearing and artifacts, particularly in smartphone photography with high-magnification digital zoom. Conventional degradation pipelines lack explicit modeling of these restoration-induced effects. To address this gap, we propose CloserFace, a one-step diffusion framework for real-world blind face restoration, trained with restoration-augmented degradations. To reduce information loss in visual prompts, we design dual-granularity visual guidance (DGVG). Global prompts provide facial structure and appearance cues, while local patch prompts preserve fine-grained information for texture reconstruction. An additive reference-conditioning design enables a shared backbone to support restoration with and without references through lightweight routing. We develop a controlled smartphone telephoto acquisition protocol to construct AfarFace, a paired test set under practical imaging and on-device processing conditions. Experiments demonstrate state-of-the-art (SOTA) quantitative performance and superior visual quality on existing benchmarks and AfarFace. CloserFace recovers realistic facial details in distant portraits and real-world degraded images. The code and model will be released at https://github.com/gobunu/CloserFace.
