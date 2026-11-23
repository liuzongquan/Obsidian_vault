---
title: "Sphere Encoder 2"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.02208"
tags: ["Sphere2", "自编码器", "图像生成"]
---

# Sphere Encoder 2

针对球面隐变量赤道集中与像素重建模糊，提出Sphere Encoder 2，在保持自编码器速度的同时提升生成质量。

[阅读原文](https://arxiv.org/abs/2610.02208)

## 内容

arXiv:2610.02208v4 Announce Type: replace
Abstract: Sphere Encoder is an autoencoder that generates images by decoding random points from a high-dimensional latent sphere. We identify two limitations of the original formulation that reduce its generation quality. First, random points concentrate near the equator relative to the pole on an encoded latent, but the training rotation never reaches this region, leaving a gap that limits one-step generation. Second, training for generation with pixel-wise reconstruction loss encourages the decoder to average over plausible images, producing blurry images that lack high-frequency details. We present Sphere Encoder 2 to address both limitations, substantially improving image generation quality while maintaining the speed and simplicity of a autoencoder. Models are released at https://github.com/kaiyuyue/sphere2.
