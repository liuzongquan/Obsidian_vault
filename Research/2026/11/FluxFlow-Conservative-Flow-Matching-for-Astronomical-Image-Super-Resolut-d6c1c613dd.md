---
title: "FluxFlow: Conservative Flow-Matching for Astronomical Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.03749"
tags: ["FluxFlow", "天文超分", "流匹配"]
---

# FluxFlow: Conservative Flow-Matching for Astronomical Image Super-Resolution

提出FluxFlow流匹配框架与DESI-HST数据集，提升地基到太空天文图像超分。

[阅读原文](https://arxiv.org/abs/2605.03749)

## 内容

arXiv:2605.03749v4 Announce Type: replace
Abstract: Ground-to-space astronomical super-resolution requires recovering space-quality images from ground-based observations that are simultaneously limited by pixel sampling resolution and atmospheric seeing, which imposes a stochastic, spatially varying PSF that cannot be resolved through upsampling alone. Existing methods rely on synthetic training pairs that fail to capture real atmospheric statistics and are prone to either over-smoothed reconstructions or hallucination sources with no physical counterpart in the observed sky. We propose FluxFlow, a conservative pixel-space flow-matching framework that incorporates observation uncertainty and source-region importance weights during training, and a training-free Wiener-regularized test-time correction to suppress hallucination sources while preserving recovered detail. We further construct the DESI--HST Dataset, the large-scale real-world benchmark comprising 19,500 real co-registered ground-to-space image pairs with real atmospheric PSF variation. Experiments demonstrate that FluxFlow consistently outperforms existing baseline methods in both photometric and scientific accuracy. Project webpage: https://i2wm.github.io/fluxflow/.
