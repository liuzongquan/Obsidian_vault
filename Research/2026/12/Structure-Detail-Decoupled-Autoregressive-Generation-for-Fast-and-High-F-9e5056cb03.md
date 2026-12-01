---
title: "Structure-Detail Decoupled Autoregressive Generation for Fast and High-Fidelity Virtual Try-On"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.11233"
tags: ["STAR-VTON", "虚拟试穿", "自回归生成"]
---

# Structure-Detail Decoupled Autoregressive Generation for Fast and High-Fidelity Virtual Try-On

提出两阶段自回归虚拟试穿框架STAR-VTON，将潜在空间结构合成与像素空间细节恢复解耦，OCR准确率从0.457升至0.849。

[阅读原文](https://arxiv.org/abs/2607.11233)

## 内容

arXiv:2607.11233v3 Announce Type: replace
Abstract: Virtual try-on (VTON) is a bi-conditional image generation problem that requires not only accurate person preservation but also faithful garment deformation and detail synthesis. Diffusion-based methods jointly model these factors in a compressed latent space, but costly multi-step denoising and latent compression limit efficiency and detail fidelity. Recent visual autoregressive (VAR) models offer a promising alternative for faster generation, yet remain unexplored for VTON due to limited bi-conditioning support. To bridge this gap, we first introduce VAR-VTON, a VAR-based VTON model with garment conditioning and structural guidance for efficient VTON. However, latent-space generation still struggles with fine-grained garment details. We argue that different VTON sub-tasks should be addressed in different representation spaces: structural synthesis such as garment warping and person layout is suited to the latent space, whereas fine-grained detail recovery should be tackled in the pixel space. Motivated by this insight, we further propose STAR-VTON, a Two-Stage AutoRegressive framework that builds upon VAR-VTON by decoupling latent-space structural synthesis from pixel-space detail recovery. Our idea is to use a matching-informed refiner to establish dense correspondences between the stage-one generation and source garment to directly map fine-grained pixel-space details. Experiments show that STAR-VTON achieves a favorable efficiency-fidelity trade-off: VAR-VTON is at least $4\times$ faster than diffusion-based counterparts with competitive quality, while the refiner improves OCR accuracy from 0.457 to 0.849 and benefits existing VTON methods as a plug-and-play module.
