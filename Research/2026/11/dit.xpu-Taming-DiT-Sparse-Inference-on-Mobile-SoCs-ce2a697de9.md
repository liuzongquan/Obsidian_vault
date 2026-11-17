---
title: "dit.xpu : Taming DiT Sparse Inference on Mobile SoCs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19261"
tags: ["DiT.XPU", "稀疏推理", "移动SoC"]
---

# dit.xpu : Taming DiT Sparse Inference on Mobile SoCs

DiT.XPU面向移动SoC优化稀疏DiT推理，结合瓦片对齐稀疏注意力与NPU/GPU协作，端到端最高提速1.56倍。

[阅读原文](https://arxiv.org/abs/2611.19261)

## 内容

arXiv:2611.19261v1 Announce Type: new
Abstract: Diffusion Transformers (DiTs) enable on-device image generation and editing but incur high attention costs at high resolutions. Existing sparse attention reduces computation, yet dynamic sparsity introduces preprocessing and irregular data accesses that poorly fit mobile NPUs. We present DiT.XPU, a sparse DiT inference framework for heterogeneous mobile SoCs. DiT.XPU combines tile-aligned sparse attention with anchor-based error compensation by exploiting slowly varying dense-sparse output residuals across denoising steps. Heterogeneous XPU collaboration overlaps NPU dense attention with GPU sparse calibration, while mask-guided dataflow reduces data transfers and layout conversion by overlapping data movement with computation. Across five DiT models on two Snapdragon smartphones, DiT.XPU achieves up to 1.56x end-to-end denoising speedup over the Hexagon-NPU backend and 11.5x attention-kernel speedup over the fastest alternative, while preserving generation quality close to dense attention. Code is available at https://github.com/IF-LAB-PKU/dit.xpu.
