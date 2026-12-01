---
title: "OP2GS: Feature-Free Gaussian Splatting with Dual Opacity for 3D Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20044"
tags: ["OP2GS", "3D实例分割", "双不透明度"]
---

# OP2GS: Feature-Free Gaussian Splatting with Dual Opacity for 3D Instance Segmentation

提出无需高维特征的OP2GS，用实例标签和实例不透明度实现3D高斯场景实例分割，在ScanNet++上优于OpenSplat3D。

[阅读原文](https://arxiv.org/abs/2605.20044)

## 内容

arXiv:2605.20044v3 Announce Type: replace
Abstract: 3D Gaussian Splatting (3DGS) provides an explicit and efficient scene representation, but its primitives do not naturally expose object-level identity. Existing methods either learn contrastive per-Gaussian features that need post-hoc clustering, or supervise identity encodings with view-consistent 2D masks. We propose OP2GS, a lightweight object-aware Gaussian representation that augments each primitive with an explicit instance label and a dedicated instance opacity $\sigma^{\*}$, which serves as an instance occupancy field for object-mask rendering. This dual-opacity formulation decouples visual appearance from instance occupancy, so that $\sigma^{\*}$ can be learned and the instance labels can be corrected without touching the appearance parameters $\sigma$ and $c$. We learn $\sigma^{\*}$ with an instance occupancy loss that follows the standard transmittance-based visibility of 3DGS. A discrete regrouping step then corrects the instance labels using multi-view mask consensus. Since no high-dimensional features are required, OP2GS can be plugged into existing 3DGS training pipelines and applied unchanged to frozen 3DGS assets. On the ScanNet++ validation set with the official class-agnostic protocol, OP2GS improves over OpenSplat3D, the strongest comparable baseline, with both SAM and EntitySeg masks; it is also best on Messy Rooms and, under the Gaga protocol, on Replica, while storing only one scalar and one integer per Gaussian. Code will be released.
