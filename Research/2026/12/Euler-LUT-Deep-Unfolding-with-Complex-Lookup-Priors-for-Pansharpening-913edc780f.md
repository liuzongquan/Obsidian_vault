---
title: "Euler-LUT: Deep Unfolding with Complex Lookup Priors for Pansharpening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01221"
tags: ["Euler-LUT", "全色锐化", "查找表"]
---

# Euler-LUT: Deep Unfolding with Complex Lookup Priors for Pansharpening

提出Euler-LUT深度展开网络，用上下文引导的复数查找表显式调整候选与PAN分量，在GF2、WV2、WV3上以少量参数取得强重建性能。

[阅读原文](https://arxiv.org/abs/2612.01221)

## 内容

arXiv:2612.01221v1 Announce Type: new
Abstract: Pansharpening reconstructs a high-resolution multispectral(HR-MS) image from a panchromatic(PAN) image and a low-resolution multispectral (LR-MS) image. Deep unfolding methods refine image estimates through learned priors, but adjustments to existing details and PAN information remain implicit in feature mappings. Thus, we propose Euler-LUT, a deep unfolding network with a context-guided complex lookup table for explicit adjustment of candidate and PAN components. After each data consistency update, a reconstruction network forms a candidate image. Queries combine local magnitude and phase relationships with LR-MS spectral information. A context adapter refines these queries using offsets predicted from neighboring pixels. The shared LUT retrieves two sets of complex coefficients to adjust candidate and PAN components separately through magnitude scaling and phase rotation. Updated queries allow these adjustments to change with the reconstruction across stages. Periodic indexing handles the phase query boundary, while complex-plane interpolation avoids averaging phase angles. The resulting correction is synthesized into a real-valued residual, then adaptively weighted at each pixel and spectral band to refine the candidate. Experiments on GF2, WV2, and WV3 demonstrate strong reconstruction performance at both resolution settings. On WV3, Euler-LUT achieves a reduced-resolution PSNR of 32.520 dB and a full-resolution QNR of 0.957 with 148.7K parameters, fewer than the compared learning-based methods.
