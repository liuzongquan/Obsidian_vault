---
title: "MAGNET: Manifold-Aware Graph Diffusion Network for Connectome Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17014"
tags: ["MAGNET", "连接组生成", "流形扩散"]
---

# MAGNET: Manifold-Aware Graph Diffusion Network for Connectome Generation

MAGNET用归一化Cholesky流形表示与图扩散生成功能脑连接组，类条件保真度提升7-21%，子类协方差对齐改善超30%。

[阅读原文](https://arxiv.org/abs/2610.17014)

## 内容

arXiv:2610.17014v2 Announce Type: replace-cross
Abstract: Functional brain connectome represents neural connectivity as a matrix of pairwise interactions between brain regions. Generation of functional connectomes is not only a question of validity; rather, having satisfied the constraints on the correlation matrix, the next step is to recover the class-conditional geometry buried under coarse labels. We propose MAGNET, a Manifold-Aware Graph Diffusion Network which uses a normalized-Cholesky representation of the manifold of correlation matrices that guarantees validity. MAGNET lifts noisy latent states into ROI-level region tokens and performs denoising with a relational inductive bias over brain atlas regions. To deal with structural problems induced by coarse labels, MAGNET employs class-anchored conditioning, amortized structural bridge, and relevance-preserving corruption. Across ABIDE, ADNI, and OASIS-3, MAGNET consistently achieves favorable results compared to previous manifold-aware approaches, demonstrating improvements of 7-21% in class-conditional fidelity ($\alpha,\beta$-F1) across three cohorts and better sampling efficiency. Moreover, while training only with strict binary labels, MAGNET is capable of maintaining clinical heterogeneity through fine substructure of the connectomes in a zero-shot setting, improving subclass covariance alignment ($\lambda$-MSE) by over 30%. These results suggest that geometric validity is a necessary but insufficient condition for clinical utility in connectome synthesis. Moreover, efforts in making the diffusion denoising class-conditional manifold aware finds utility beyond the highly curved brain connectome generation as this is a critical problem in various general settings. The code repository can be found at https://github.com/protyayofficial/MAGNET.
