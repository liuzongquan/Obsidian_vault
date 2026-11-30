---
title: "Beyond a single frame: multi-frame reflection removal"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37792"
tags: ["MFRR-DiT", "多帧去反射", "锚中心注意力"]
---

# Beyond a single frame: multi-frame reflection removal

发布MulVi多帧去反射数据集，并提出MFRR-DiT扩散Transformer框架与锚中心注意力。

[阅读原文](https://arxiv.org/abs/2611.37792)

## 内容

arXiv:2611.37792v1 Announce Type: new
Abstract: Multi-frame reflection removal (MFRR) offers a promising research direction by exploiting complementary information across different viewpoints. However, it remains underexplored due to the scarcity of training data, complex cross-frame dependencies, and interference from local motion. In this paper, we attempt to address these issues. First of all, we introduce MulVi, the pioneering dataset specifically designed for MFRR, consisting of a training set generated through 3D scene-based rendering and real-world benchmarks for comprehensive evaluation. Building upon MulVi, we propose MFRR-DiT, an end-to-end Diffusion Transformer framework that formulates MFRR as a multi-image-conditioned generation task, enabling cross-view information aggregation without explicit geometric alignment. To better exploit the anchor-centric nature of MFRR, we develop Anchor-Centric Attention (ACA), which regulates cross-frame interactions to facilitate complementary information aggregation while mitigating interference from local motion. Furthermore, we introduce a test-time frame sampler that accommodates a variable number of candidate frames and selects informative and complementary auxiliary observations. Extensive experiments demonstrate that MFRR-DiT outperforms existing reflection removal methods on challenging real-world benchmarks.
