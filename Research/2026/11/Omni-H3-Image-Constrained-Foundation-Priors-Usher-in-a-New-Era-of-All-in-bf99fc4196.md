---
title: "Omni-H3-Image: Constrained Foundation Priors Usher in a New Era of All-in-One Blind Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28836"
tags: ["Omni-H3", "盲图像复原", "后验投影"]
---

# Omni-H3-Image: Constrained Foundation Priors Usher in a New Era of All-in-One Blind Image Restoration

提出Omni-H3三阶段约束后验投影框架，仅加0.92M参数即让通用图像模型在退化场景PSNR提升4.73dB。

[阅读原文](https://arxiv.org/abs/2611.28836)

## 内容

arXiv:2611.28836v1 Announce Type: new
Abstract: Off-the-shelf unified image models such as 33B MiniMax-H3-Image, FLUX.1-Kontext, and Qwen-Image-Edit-2511 synthesize crisp textures yet collapse to 11.33-16.74 dB PSNR across 429 degraded public restoration scenes due to spatial drift, chromatic hallucination, and semantic fabrication. We present Omni-H3-Image (Omni-H3), an approximate three-stage constrained posterior projection framework over unmodified MiniMax-H3-Image and Qwen3-VL-32B using only a 0.92M-parameter auxiliary weather pre-conditioner (<0.003% of backbone weights). Omni-H3 unifies blind physics-VLM sensing with exact-32 px lattice anchoring, joint affine-Wiener-Butterworth projection in opponent YCbCr space, and closed-loop Z=4 text verification with sub-Nyquist abstention. Across 925 blind tasks against 11 external SOTA baselines -- five public benchmarks (N=647), Dev-160, and a held-out locked\_test suite (N=118) -- Omni-H3 recovers +4.73 dB degraded-scene PSNR over Base H3 (21.47 vs. 16.74 dB; +6.27-10.14 dB over other omni backbones) while winning overall #1 DISTS (0.207), #1 NIQE (4.45), and #1 Edge-F1 (0.807) on all 429 degraded public scenes (MUSIQ 66.8 vs. 40-44 for discriminative SOTA), 76.59 dB on CBSD68 Clean, -91.6% Urban100 chroma drift, #1 2K Dev Non-Clean DISTS (0.202), and #1 locked\_test 2K DISTS (0.173) and 132-ROI SubCER, cutting pre-annotated 132-ROI SubCER from 0.456 to 0.319 under non-Qwen RapidOCR (PP-OCRv4) (with recognizer-dependent tradeoffs under TrOCR-large-str).
