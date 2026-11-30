---
title: "Pictura: Generating Images with Strokes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36305"
tags: ["Pictura", "笔画生成", "贝塞尔曲线"]
---

# Pictura: Generating Images with Strokes

Pictura用小型DiT从文本和噪声画布生成256条贝塞尔笔画，经可微渲染合成图像并支持笔画编辑。

[阅读原文](https://arxiv.org/abs/2611.36305)

## 内容

arXiv:2611.36305v1 Announce Type: new
Abstract: A person draws a scene in strokes; a text-to-image model paints it in pixels. We ask whether images can be generated the way people draw them, by placing a few structured strokes rather than pixel by pixel. We build Pictura: a small DiT that maps a noise canvas and a frozen CLIP embedding to 256 B\'ezier strokes, which a differentiable renderer composites into an image in one forward pass. Its output is 3,584 stroke parameters rather than 196,608 pixel values, and editing it means moving, reshaping or recolouring a stroke, not repainting pixels. On the 1,000 COCO images it was trained on, Pictura reaches 19.13 dB PSNR against 12.01 dB for a standard diffusion model of comparable size and budget. A one-step pixel regression scores higher still on PSNR, but its output is a deterministic function of the caption: it recalls images rather than generating them. On a corpus of Stable Diffusion renders, the stroke-parameter space yields the lowest KID: 0.264, against 0.308 in pixel space and 0.420 in ResNet-feature space. Three things come out of this: a controlled comparison that isolates the output representation, a decomposition that separates dimension from structure, and a one-step generator whose low-dimensional output can be edited directly. Whether the same holds at larger scale, and whether strokes can carry object-level meaning, remains open.
