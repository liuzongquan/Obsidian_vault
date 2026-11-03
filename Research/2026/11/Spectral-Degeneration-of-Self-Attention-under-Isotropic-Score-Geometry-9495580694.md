---
title: "Spectral Degeneration of Self-Attention under Isotropic Score Geometry"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02778"
tags: ["自注意力", "谱退化", "softmax"]
---

# Spectral Degeneration of Self-Attention under Isotropic Score Geometry

用理想化谱模型证明softmax将注意力矩阵的体谱压缩至零，稳定秩在双向与因果注意力下表现不同。

[阅读原文](https://arxiv.org/abs/2611.02778)

## 内容

arXiv:2611.02778v1 Announce Type: cross
Abstract: We study the spectral structure of the self-attention matrix in Transformer models through an idealized spectral model for the pre-softmax score matrix. Motivated by the rotational isotropy of query and key representations, our model replaces the random token-space orientation of the score matrix by its canonical singular-value representative with a logarithmic spike--bulk separation. Empirical diagnostics on pretrained vision and language transformers motivate this model: token-space singular matrices have nearly uniform eigen-angle distributions, and score spectra are dominated by a small number of effective directions. We then prove that the row-wise softmax map transforms this structure into a degenerate attention matrix: dominant modes are preserved, whereas the bulk spectral distributions concentrate at zero. Stable rank remains bounded for bidirectional attention but grows logarithmically for causal attention. Within the canonical model, these results explain how attention can preserve a small number of dominant directions while compressing the remaining bulk modes.
