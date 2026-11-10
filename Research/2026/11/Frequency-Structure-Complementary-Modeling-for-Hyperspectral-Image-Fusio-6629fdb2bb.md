---
title: "Frequency-Structure Complementary Modeling for Hyperspectral Image Fusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10413"
tags: ["FSCM-Net", "高光谱融合", "频率校准注意力"]
---

# Frequency-Structure Complementary Modeling for Hyperspectral Image Fusion

提出频率-结构互补建模网络FSCM-Net，耦合频域注意力与结构自适应融合，提升高光谱图像融合的空间与光谱质量。

[阅读原文](https://arxiv.org/abs/2611.10413)

## 内容

arXiv:2611.10413v1 Announce Type: cross
Abstract: Existing methods mainly rely on convolutional aggregation or attention-based spatial-spectral interaction. However, conventional feature-domain attention does not explicitly characterize variation patterns along spatial-token and learned latent-channel coordinates, while spatially shared local operators lack the flexibility to adapt neighborhood aggregation to heterogeneous structures. To address these limitations, we propose a Frequency-Structure Complementary Modeling Network (FSCM-Net), which couples frequency-aware dependency learning with structure-adaptive local refinement. Specifically, a Spatial-Spectral Frequency Calibration Attention (SSFCA) module constructs spatial-token affinities from Fourier-interacted query-key representations and builds latent-channel affinities after input-conditioned frequency filtering along learned channel coordinates. The latent-channel response is then calibrated by a learned shared gain and combined with the spatial-token response. Complementarily, a Structure-Coherent Dynamic Feature Fusion (SC-DFF) module combines regularized structure-tensor cues from MSI features with context-modulated HSI detail representations to generate channel- and position-dependent aggregation kernels. This design makes local HSI refinement responsive to smooth regions, edges, and textures while maintaining spectral fidelity. The two modules are progressively integrated within a multiscale encoder-decoder to coordinate representation-level interaction and structure-adaptive reconstruction. Experiments on two simulated benchmarks and one real remote-sensing dataset demonstrate favorable performance against representative fusion methods in spatial detail reconstruction and spectral preservation.
