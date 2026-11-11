---
title: "X Marks the Spot: Diffusion for Image Geolocalization with Location Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13180"
tags: ["图像地理定位", "潜扩散", "DIG"]
---

# X Marks the Spot: Diffusion for Image Geolocalization with Location Representations

提出Location Autoencoder加潜扩散模型DIG做图像地理定位，三个基准上超越坐标生成式方法。

[阅读原文](https://arxiv.org/abs/2611.13180)

## 内容

arXiv:2611.13180v1 Announce Type: new
Abstract: Image geolocalization predicts the location at which a photo was taken. Accurate geolocalization requires discriminating between both physically and semantically adjacent areas on Earth. However, prior diffusion-based approaches predict locations by generating coordinates, which are semantically unstable over space. We avoid this limitation by learning geolocalization behavior in the pretrained representation spaces of location encoders, which provide both positional and semantic understanding. To make this space usable for coordinate prediction, we introduce a Location Autoencoder (LAE), which pairs a frozen location encoder with a learned decoder mapping embeddings back to coordinates with kilometer-level accuracy worldwide. In the LAE space, we train DIG, a latent diffusion model that transports noise to location embeddings conditioned on image features. DIG consistently outperforms coordinate-based generative models and sets a new state of the art for parametric geolocalization on three benchmarks: OSV-5M, Im2GPS3k, and YFCC4k. Notably, DIG is the first generative model to outperform retrieval-based methods, and further improves retrieve-and-rerank systems when used as a prior. Code and models will be released.
