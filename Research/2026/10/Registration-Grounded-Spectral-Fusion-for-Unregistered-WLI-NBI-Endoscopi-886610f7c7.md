---
title: "Registration-Grounded Spectral Fusion for Unregistered WLI/NBI Endoscopic Lesion Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.26395"
tags: ["WLI/NBI融合", "内镜分割", "配准"]
---

# Registration-Grounded Spectral Fusion for Unregistered WLI/NBI Endoscopic Lesion Segmentation

提出以对应关系为条件的模态非对称复谱融合框架，用于未配准WLI/NBI内镜病灶分割，在FAHSYSU与PICCOLO上优于现有方法。

[阅读原文](https://arxiv.org/abs/2607.26395)

## 内容

arXiv:2607.26395v2 Announce Type: replace
Abstract: White-light imaging (WLI) and narrow-band imaging (NBI) provide complementary cues for endoscopic lesion segmentation, yet their sequential acquisition often results in spatially inconsistent observations. The central challenge is not merely to establish cross-modal correspondence, but to determine how complementary information should be incorporated when such correspondence is uncertain. To address this issue, we propose a correspondence-conditioned, modality-asymmetric complex spectral fusion framework for paired-but-unregistered WLI/NBI segmentation. The framework first establishes bidirectional feature correspondence through topology-regularized registration and derives local reliability from post-warping feature discrepancies. Rather than simply reweighting fused features, the estimated reliability directly controls the construction of modality-asymmetric polar representations, where WLI-derived cues primarily parameterize appearance-related moduli and NBI-derived cues parameterize structure-sensitive angular components. The resulting complex representations are further refined through Fourier-domain recalibration with reliability-biased residual reconstruction. Experiments on FAHSYSU and PICCOLO demonstrate competitive improvements over existing segmentation methods. Module ablations, modality-role reversal, and reliability analyses further support the effectiveness of correspondence-conditioned polar representation learning.
