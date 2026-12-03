---
title: "Frequency-Steered VAEs: Restoring Fine Details in Low-Resolution Latents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02680"
tags: ["FS-VAE", "高频重建", "潜空间扩散"]
---

# Frequency-Steered VAEs: Restoring Fine Details in Low-Resolution Latents

论文提出跨分辨率微调框架FS-VAE，用高分辨率VAE教师以分频带可转向金字塔目标监督低分辨率VAE，在不扩通道条件下恢复细节。

[阅读原文](https://arxiv.org/abs/2612.02680)

## 内容

arXiv:2612.02680v1 Announce Type: new
Abstract: Latent diffusion models (LDM) rely on VAEs to compress visual inputs for computational efficiency, which is particularly consequential for very high resolution visual inputs. Through an in-depth interpretability analysis, we show that this compression disproportionately degrades high-frequency information at lower spatial resolutions, discarding fine details such as facial features or text patterns. Building on this insight, we propose a cross-resolution finetuning framework we call FS-VAE that uses a higher-resolution VAE as a teacher to supervise its lower-resolution counterpart, recovering lost frequency information via a band-wise steerable-pyramid objective. FS-VAE enables richer reconstruction from low-resolution latents without expanding channel dimensions, reference encoders, external models, or retraining downstream diffusion architectures. Furthermore, we analyze the impact of distinct loss objectives on reconstruction quality and demonstrate our approach's generalizability across diverse image and video VAEs. By preserving the original architecture and latent dimensionality, FS-VAE acts as an efficient, plug-and-play replacement for existing LDM pipelines.
