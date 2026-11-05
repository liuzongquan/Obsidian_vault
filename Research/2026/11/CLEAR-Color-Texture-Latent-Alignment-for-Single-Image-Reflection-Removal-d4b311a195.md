---
title: "CLEAR: Color-Texture Latent Alignment for Single Image Reflection Removal"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05969"
tags: ["CLEAR", "反光去除", "潜空间对齐"]
---

# CLEAR: Color-Texture Latent Alignment for Single Image Reflection Removal

提出CLEAR颜色-纹理潜空间对齐框架，用扩散先验和特征对齐实现单图反光去除。

[阅读原文](https://arxiv.org/abs/2611.05969)

## 内容

arXiv:2611.05969v1 Announce Type: new
Abstract: Single Image Reflection Removal (SIRR) seeks to recover the transmitted scene from a photograph captured through glass. Recent latent restoration methods use pretrained generative priors, but many recover detail by feeding high-frequency features from the degraded input back into the decoder. This works for degradations such as blur, noise, or haze, where input detail mostly belongs to the scene. It is less suitable for SIRR, where reflections add a second structured layer: directly reusing the input's skip connections can sharpen the image while also bringing reflection edges back. Latent compression also introduces color drift and fine-detail loss.
We propose CLEAR (Color-Texture LatEnt Alignment for Single Image Reflection Removal), a deterministic, single-timestep, non-iterative latent framework that uses a pretrained latent diffusion backbone as a natural-image prior. A physics-guided separator organizes the prediction around the transmission, reflection, and residue formation model and outputs coarse layer latents in one forward pass. The Hybrid Feature Alignment Module (HFAM) then treats input-derived skips as contaminated layer-mixture features. It rectifies their high-frequency content with a clean-transmission-aligned color query, learned from the input features themselves under ground-truth feature supervision, keeping transmission-consistent texture while attenuating reflection-colored detail. CLEAR achieves the best average across fidelity and perceptual metrics on six real-world benchmarks and the lowest LPIPS on every dataset, with the largest gains on the hardest benchmarks.
