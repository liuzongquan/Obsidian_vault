---
title: "Matisse: Evidence-Space Reasoning for Active 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38746"
tags: ["Matisse", "主动重建", "证据不确定性"]
---

# Matisse: Evidence-Space Reasoning for Active 3D Reconstruction

提出免训练Matisse，用生成式3D模型交叉注意力证据估计不确定性，GSO30倒角距离降12.7%。

[阅读原文](https://arxiv.org/abs/2609.38746)

## 内容

arXiv:2609.38746v2 Announce Type: replace
Abstract: How can a 3D reconstruction system acquire and retain useful information to understand the geometry of a scene from partial views under a limited computation budget? Existing active view acquisition methods typically estimate uncertainty over observed or instantiated geometry, limiting their ability to reason about unseen structure, while long-horizon reconstruction methods often retain redundant observations. We introduce Matisse, a training-free framework that unifies active reconstruction and keyframe selection by leveraging evidence provided by a pretrained generative 3D model. Matisse estimates Evidential Uncertainty from cross-attention evidence associated with 3D latent tokens and derives an Evidential Information Gain to guide both view acquisition and keyframe selection based on the expected reduction in posterior entropy. Matisse supports multi-object scenes through occlusion-aware, object-balanced aggregation and propagates uncertainty through intermediate latents to avoid full reconstruction during planning. Matisse reduces Chamfer distance by 12.7%, 3.8%, and 9.2% on GSO30, YCB-V, and Replica, respectively, relative to the best baseline on each dataset, and achieves a $1.50\times$ end-to-end speedup over the best active reconstruction baseline on GSO30 with the same backend. In the GSO30 keyframe selection experiment for long-horizon reconstruction, Matisse achieves 18.3% lower Chamfer distance than Stream3D and approaches convergence using roughly 20% as many views.
