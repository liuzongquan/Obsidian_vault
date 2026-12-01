---
title: "Dual-Camera Multi-Reference Smartphone Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41664"
tags: ["多参考超分", "双相机", "手机影像"]
---

# Dual-Camera Multi-Reference Smartphone Super-Resolution

提出双相机多参考超分辨率管线，用多张长焦图增强广角锚点，输出最高15K×20K。

[阅读原文](https://arxiv.org/abs/2611.41664)

## 内容

arXiv:2611.41664v1 Announce Type: new
Abstract: Modern smartphones increasingly target very high-resolution imaging through advances in both optics and computational photography. Telephoto cameras provide access to finer spatial detail, but only cover a restricted field of view. One way to extend this detail across a larger scene is to capture multiple telephoto views and stitch them together; however, stitching lacks a global reference for preserving consistent geometry and appearance. Conventional dual-camera reference-based super-resolution (RefSR) instead uses a wide-angle image as the reconstruction target and transfers high-resolution details from a telephoto image, but enhancement remains limited to their fixed overlap. We generalize this setting to multi-reference super-resolution, where a wide-angle anchor is enhanced using multiple telephoto observations covering its full field-of-view. We develop a guided smartphone capture and processing pipeline for these sequentially captured, unsynchronized references, which may differ due to perspective, parallax, exposure, and occlusions. The pipeline retrieves local telephoto references, transfers their details using a RefSR transformer, and applies generative restoration conditioned on the wide-angle anchor where reliable reference information is unavailable. We demonstrate the system with scans containing up to 36 telephoto images and produce full-frame outputs at resolutions up to $15\mathrm{K}\times20\mathrm{K}$. Project page: https://dual-camera-multi-ref-sr.github.io/
