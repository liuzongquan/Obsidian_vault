---
title: "A Spectral Renormalization-Group View of Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00422"
tags: ["谱重整化群", "幂律谱", "Muon"]
---

# A Spectral Renormalization-Group View of Learning

用Wilsonian重整化群视角研究神经网络层谱，提出α约2的边际条件并推导WW-PGD优化器扩展。

[阅读原文](https://arxiv.org/abs/2611.00422)

## 内容

arXiv:2611.00422v2 Announce Type: replace-cross
Abstract: We study how the layers in deep neural networks (NNs) converge, using Wilsonian Renormalization-Group (RG) ideas to organize the spectral picture. During training, these layers often develop heavy-tailed power-law (PL) spectra, and the strongest checkpoints often appear near the PL exponent $\alpha\approx 2$. This pattern raises a simple question: why should this value mark a well-trained layer? The answer is both statistical and physical. Our statistical hypothesis is that $\alpha=2$ marks the boundary between stable if not optimal learning and overfitting via non-self-averaging. The physical answer is that the same value makes the spectral energy gain scale evenly across logarithmic spectral scales, which is the proposed Wilsonian marginal condition. We then apply the ERG trace-log condition, the proposed SETOL theory, which we justify by taking volume-preserving, scale-invariant transformations to remove arbitrary layer scale along the proposed RG flow. The resulting spectral RG flow connects the HTSR and SETOL theories to optimizers such as Muon, and motivates a new optimizer extension, WW-PGD. Together, these results point toward a spectral Renormalization-Group view of learning, in which NNs may approach shared spectral structure in the settings studied here.
