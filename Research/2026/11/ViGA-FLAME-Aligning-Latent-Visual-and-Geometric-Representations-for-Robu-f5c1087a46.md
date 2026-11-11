---
title: "ViGA-FLAME: Aligning Latent Visual and Geometric Representations for Robust 3D Head Expression Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14218"
tags: ["ViGA-FLAME", "头部表情", "FLAME"]
---

# ViGA-FLAME: Aligning Latent Visual and Geometric Representations for Robust 3D Head Expression Estimation

提出ViGA-FLAME，将视觉特征对齐到FLAME几何潜空间，提升大角度与严重形变下3D头部表情估计。

[阅读原文](https://arxiv.org/abs/2611.14218)

## 内容

arXiv:2611.14218v1 Announce Type: new
Abstract: Estimating 3D head expression from a single image requires mapping visual appearance to underlying facial geometry. We propose ViGA-FLAME, a two-stage framework that aligns semantic visual features with a structured geometric latent space. First, a Parametric-Geometric Variational Autoencoder (PG-VAE) learns a unified representation of canonical head surfaces and FLAME parameters, supporting both detailed surface reconstruction and interpretable parameter recovery. Supervision on geometry and parameters, together with consistency between the two decoding branches, connects surface detail with parametric structure. Second, a trainable Visual-Geometric Adapter (ViGA) maps features from a pretrained semantic visual encoder into this latent space. Asymmetric attention enables ViGA to align semantic image features from the visual encoder with the structured geometric information represented in the PG-VAE latent space, without altering the original visual stream. By grounding image evidence in this latent prior, ViGA-FLAME enables robust 3D head expression estimation across severe facial deformations and large viewing angles, efficiently improving robustness over competing feed-forward methods.
