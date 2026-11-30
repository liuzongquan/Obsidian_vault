---
title: "ScopeBind: Attributing Edited Images to Registered Watermarked Releases"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37040"
tags: ["ScopeBind", "水印归因", "编辑图像"]
---

# ScopeBind: Attributing Edited Images to Registered Watermarked Releases

提出ScopeBind，将编辑图像归因到已注册水印版本，在强生成重建下实现高精确归因。

[阅读原文](https://arxiv.org/abs/2611.37040)

## 内容

arXiv:2611.37040v1 Announce Type: new
Abstract: Attributing an edited image to a registered watermarked release faces a central tension: visual retrieval can match an edited image to its archived original even when it never descended from a watermarked release, whereas generative reconstruction often preserves scene content while erasing readable watermark codes. We present ScopeBind, a registered-release attribution framework that recovers exact release identifiers without a candidate claim at inference. ScopeBind combines global and local watermark hypotheses with a conditional original-gallery proposal, then verifies each candidate via a release-specific orthogonal latent decomposition derived from the registered original-release pair. Projecting the query displacement onto the issuance direction measures alignment with the watermarked release, while the orthogonal remainder retains content-consistency evidence that cancels out of endpoint distances. Using the same representation, a constrained manifold-aligned fusion rule strengthens watermark survivability before registration without retraining the codecs. Across natural and generated domains, ScopeBind reaches up to 97.50% and 89.38% exact attribution under strong generative reconstruction, outperforming the strongest public baseline by over 34 percentage points on COCO while keeping transfer and unmarked false acceptances near zero. Cross-editor tests on Stable Diffusion XL and InstructPix2Pix, writer-transfer studies, and gallery scaling to 10,000 originals confirm its robustness and scalability.
