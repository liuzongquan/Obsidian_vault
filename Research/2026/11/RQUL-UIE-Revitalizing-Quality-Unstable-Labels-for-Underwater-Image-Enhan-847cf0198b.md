---
title: "RQUL-UIE: Revitalizing Quality-Unstable Labels for Underwater Image Enhancement via In-Dataset Self-Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.06176"
tags: ["RQUL-UIE", "水下图像", "自监督"]
---

# RQUL-UIE: Revitalizing Quality-Unstable Labels for Underwater Image Enhancement via In-Dataset Self-Supervision

论文提出RQUL-UIE，用输入到参考的估计校正分配监督层级，并做频率调制纹理细化，在三个评测集四项指标上整体最佳。

[阅读原文](https://arxiv.org/abs/2606.06176)

## 内容

arXiv:2606.06176v5 Announce Type: replace
Abstract: Learning-based underwater image enhancement (UIE) often relies on paired datasets whose reference images vary substantially in quality. Treating these references as equally reliable targets limits enhancement performance, while filtering pairs with modest corrections reduces the available supervision. We propose RQUL-UIE, a framework that uses estimated input-to-reference correction to determine where each reference supervises a shared recurrent enhancer. Specifically, level-wise latent space enhancement (LLSE) assigns smaller estimated corrections to shallower supervision stages and larger corrections to deeper stages, allowing all pairs to contribute without additional references or quality annotations. To compensate for detail loss caused by the variational Autoencoder (VAE)'s lossy compression, texture refinement via frequency modulation (TRFDM) draws on cues retained in the raw image. Evaluated against 12 baselines, the proposal achieves the best overall performance across four metrics on the three evaluation collections. Qualitative comparisons further show improved color balance and clearer structures in degraded underwater scenes. Project link https://github.com/Haru2022/RQUL-UIE
