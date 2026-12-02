---
title: "Reason2Relight: Relighting Gaussian Scenes with VLM Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02417"
tags: ["Reason2Relight", "3DGS重光照", "VLM先验"]
---

# Reason2Relight: Relighting Gaussian Scenes with VLM Priors

提出Reason2Relight，用视觉语言模型按材质部件推断粗糙度与金属度，将3D高斯场景转为可重光照资产。

[阅读原文](https://arxiv.org/abs/2612.02417)

## 内容

arXiv:2612.02417v1 Announce Type: new
Abstract: We introduce Reason2Relight, a method that converts any existing 3D Gaussian scene into a relightable representation by inferring materials through vision-language reasoning instead of inverse rendering. Recovering PBR materials from images is highly ambiguous. Inverse rendering requires accurate geometry, which real captures rarely provide, while current diffusion priors estimate roughness and metallicity inconsistently and with a systematic bias. Our key observation is that these two properties are largely semantic: they are approximately constant within an object part and follow from the surface's material and finish. We therefore segment rendered views of the scene into material parts and ask a pretrained vision-language model (VLM) to estimate their roughness and metallicity. With its world knowledge, the VLM is far more accurate than diffusion predictors. To obtain these parts, the VLM audits class-agnostic instance proposals and directs a promptable segmenter to split those that mix materials. We fuse the per-part estimates and diffusion-predicted albedo into per-Gaussian PBR attributes on the fixed geometry, without estimating the original scene illumination. Our method outperforms state-of-the-art inverse rendering approaches in material estimation and relighting across synthetic and real-world scenes, turning Gaussian reconstructions into high-quality relightable assets.
