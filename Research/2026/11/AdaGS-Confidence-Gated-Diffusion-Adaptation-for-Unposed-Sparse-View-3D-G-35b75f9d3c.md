---
title: "AdaGS: Confidence-Gated Diffusion Adaptation for Unposed Sparse-View 3D Gaussian Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.21535"
tags: ["AdaGS", "稀疏视角", "高斯泼溅"]
---

# AdaGS: Confidence-Gated Diffusion Adaptation for Unposed Sparse-View 3D Gaussian Reconstruction

提出置信门控扩散适配框架AdaGS，抑制浮动伪影并融合跨视图几何证据，提升无位姿稀疏视角重建。

[阅读原文](https://arxiv.org/abs/2602.21535)

## 内容

arXiv:2602.21535v2 Announce Type: replace
Abstract: Sparse-view outdoor 3D reconstruction remains challenging for Gaussian splatting. Although diffusion restorers can provide additional pseudo-view supervision, we identify a failure pattern in diffusion-guided reconstruction: an unguided diffusion model may misinterpret floating artifacts and complete them into plausible but non-existent scene structures. To mitigate this challenge, we propose a confidence-gated diffusion adaptation framework for unposed sparse-view reconstruction. We introduce an artifact-aware adapter that is trained in two stages on our constructed Gaussian artifact dataset. The adapter suppresses floater-induced visual cues before diffusion restoration, while bidirectional confidence fusion accepts generated regions only when they are supported by cross-view geometric evidence. Furthermore, we introduce a Gaussian stabilization strategy to attenuate Gaussians that exhibit weak multi-view inconsistency, preventing them from repeatedly triggering hallucinations in later optimization. Extensive experiments on three outdoor datasets demonstrate that our method improves rendering fidelity and pose accuracy over existing approaches.
