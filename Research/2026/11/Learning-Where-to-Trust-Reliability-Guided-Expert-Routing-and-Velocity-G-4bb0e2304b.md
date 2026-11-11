---
title: "Learning Where to Trust: Reliability-Guided Expert Routing and Velocity Gating for 3D Deformable Registration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36672"
tags: ["ReliMorph", "3D配准", "可靠性路由"]
---

# Learning Where to Trust: Reliability-Guided Expert Routing and Velocity Gating for 3D Deformable Registration

提出ReliMorph按对应可靠性路由空间专家并门控残差速度，提升单模态和多模态3D形变配准。

[阅读原文](https://arxiv.org/abs/2610.36672)

## 内容

arXiv:2610.36672v2 Announce Type: replace
Abstract: Deformable image registration relies on accurate anatomical correspondences. However, explicitly coupling local matching reliability with spatial context selection and deformation update strength remains insufficiently explored in learning-based registration. This challenge is particularly pronounced in homogeneous, weakly textured, and severely deformed regions, where ambiguous matches may induce erroneous deformation updates. We propose ReliMorph, a reliability-routed symmetric framework for 3D deformable registration that couples correspondence assessment with spatial context selection and update strength.Local correlation distributions characterize correspondence ambiguity using shared anatomical features with modality-specific adaptation. These reliability cues guide spatial expert fusion and gate residual velocities during coarse-to-fine refinement. Updated inverse-inconsistency feedback guides routing and gating at finer pyramid levels. To our knowledge, ReliMorph is the first 3D deformable registration framework to jointly condition spatial expert routing and residual velocity gating on correspondence reliability. Extensive experiments demonstrate that ReliMorph consistently outperforms competing methods in anatomical overlap, highlighting its effectiveness across unimodal and multimodal registration tasks.
