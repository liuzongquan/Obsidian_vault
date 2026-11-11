---
title: "Dark Matters: VAE-Aware HDR Encoding for SDR-to-HDR Video Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13504"
tags: ["EquivFlow", "HDR重建", "VAE"]
---

# Dark Matters: VAE-Aware HDR Encoding for SDR-to-HDR Video Reconstruction

提出曝光等变可逆编码EquivFlow，缓解冻结VAE暗部色度坍缩，提升SDR转HDR保真。

[阅读原文](https://arxiv.org/abs/2611.13504)

## 内容

arXiv:2611.13504v1 Announce Type: cross
Abstract: SDR-to-HDR reconstruction is an ill-posed problem in which clipped highlights, crushed shadows, and quantization artifacts must be recovered while preserving the original content. Latent diffusion models provide powerful generative priors for restoring missing detail, but their effectiveness is constrained by how HDR signals pass through the pretrained VAE. We find that common log-like encodings suppress low-luminance chromatic differences before generation, producing a dark-side collapse in the frozen-VAE latent. We introduce EquivFlow, a compact, invertible exposure-equivariant encoding that maps exposure changes to additive shifts while retaining a scale-independent chromatic component, without modifying the VAE. Encoding-level tests across pretrained image and video VAEs show that its exposure structure and deep-dark chroma transport persist across the tested hosts. Integrated into SDR-to-HDR video diffusion, EquivFlow delivers consistent chromatic-fidelity gains across the tested settings while retaining competitive reconstruction fidelity.
