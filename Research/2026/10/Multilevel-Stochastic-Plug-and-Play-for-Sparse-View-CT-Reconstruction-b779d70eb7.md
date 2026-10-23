---
title: "Multilevel Stochastic Plug-and-Play for Sparse-View CT Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.24567"
tags: ["ML-SPnP", "稀疏视角CT", "多层级"]
---

# Multilevel Stochastic Plug-and-Play for Sparse-View CT Reconstruction

提出小波多分辨率上的多层级随机即插即用方法ML-SPnP，在20-50视角CT重建中质量相当但耗时更少。

[阅读原文](https://arxiv.org/abs/2606.24567)

## 内容

arXiv:2606.24567v2 Announce Type: replace
Abstract: Sparse-view computed tomography (SVCT) reduces radiation exposure and acquisition time, but the limited number of projection views makes the reconstruction problem severely ill-posed and leads to streak artifacts when analytical methods are used. Plug-and-Play (PnP) methods combine data fidelity with learned image priors, while stochastic PnP methods use re-noising to reduce the mismatch between denoiser training inputs and reconstruction iterates. However, these methods often require many iterations, which limits their practical efficiency. In this work, we propose Multilevel Stochastic Plug-and-Play (ML-SPnP), a multilevel (ML) stochastic PnP method for SVCT reconstruction formulated on wavelet multiresolution analysis (MRA) approximation spaces. The method combines coarse-to-fine initialization with a finite sequence of multilevel corrections using resolution-specific denoisers. Under suitable assumptions, the fine-level iterations following the finite multilevel phase inherit the convergence guarantees of the underlying stochastic PnP algorithm. Experiments on two CT datasets with 20-50 projection views show that ML-SPnP achieves reconstruction quality comparable to the evaluated stochastic PnP methods, while generally requiring less reconstruction time. These results support multilevel acceleration as an effective strategy for reducing the computational cost of stochastic PnP reconstruction. The code will be made publicly available at https://github.com/antoinedepaepe/ml-spnp.
