---
title: "Count Once, Carry Through: A Training-Free Framework for Numerically Aligned Text-to-Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39442"
tags: ["OTC", "文本生成视频", "计数一致性"]
---

# Count Once, Carry Through: A Training-Free Framework for Numerically Aligned Text-to-Video Generation

提出OTC免训练框架，先观察并修正数值锚点再在视频生成中传播，四个视频扩散骨干计数准确率平均提升9.0个百分点。

[阅读原文](https://arxiv.org/abs/2611.39442)

## 内容

arXiv:2611.39442v1 Announce Type: cross
Abstract: Text-to-video diffusion models often struggle to generate the specified number of objects and maintain that count throughout a video. A key challenge is that count estimates are less reliable early in denoising, whereas the global layout is already difficult to revise in later steps. We introduce OTC (Observe, Think, and Carry), a training-free framework that separates numerically aligned anchor generation from temporal propagation. Observe identifies instances in a draft anchor latent by associating self-attention clusters with object categories through cross-attention. Think performs localized edits and verifies their outcomes by recounting. Carry uses the resulting numerical anchor latent as a spatial reference during video generation. Carry Guidance (Carry-CFG) combines text guidance with the contrast between predictions conditioned on the clean anchor and its re-noised counterpart, allocating stronger anchor guidance to instance regions. Experiments on CountBench across four video diffusion backbones show average gains of 9.0 and 6.6 percentage points in counting accuracy and temporal count consistency, respectively, over the corresponding base configurations. Under the same evaluation settings, OTC also outperforms NUMINA.
