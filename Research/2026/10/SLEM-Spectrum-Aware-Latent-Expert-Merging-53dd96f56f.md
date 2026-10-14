---
title: "SLEM: Spectrum-Aware Latent Expert Merging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16484"
tags: ["SLEM", "专家合并", "MoE压缩"]
---

# SLEM: Spectrum-Aware Latent Expert Merging

提出SLEM谱感知潜在专家合并框架，无需校准数据压缩MoE模型，在数学推理和代码生成上表现更优。

[阅读原文](https://arxiv.org/abs/2610.16484)

## 内容

arXiv:2610.16484v1 Announce Type: cross
Abstract: Mixture-of-Experts (MoE) models scale model capacity efficiently by activating only a small subset of experts for each input, while still requiring all parameters to be stored in memory, resulting in substantial memory overhead. Expert merging techniques have recently emerged as a promising compression paradigm that reduces this overhead by consolidating multiple experts into a smaller set. However, existing approaches have two key limitations: (i) direct convex interpolation in parameter space is not generally guaranteed to yield meaningful interpolation of expert functions; and (ii) estimating expert similarity or merging coefficients often relies on calibration data, introducing dependence on the calibration distribution. To address these limitations, we propose Spectrum-Aware Latent Expert Merging (SLEM), a calibration-free expert merging framework that occurs in a structured latent representation of expert weights using a VAE. SLEM groups experts within and across layers based on latent similarities and derives merging coefficients from expert weight spectra. It then performs geometry-aware latent interpolation and decodes the resulting representations into merged expert weights. Compared with existing expert merging methods, SLEM achieves comparable or better performance on general knowledge benchmarks and higher average performance on generation benchmarks involving mathematical reasoning and code generation.
