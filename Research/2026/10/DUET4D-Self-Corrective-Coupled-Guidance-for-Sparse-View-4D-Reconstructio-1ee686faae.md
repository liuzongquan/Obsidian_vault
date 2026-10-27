---
title: "DUET4D: Self-Corrective Coupled Guidance for Sparse-View 4D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35002"
tags: ["DUET4D", "4D重建", "稀疏视角"]
---

# DUET4D: Self-Corrective Coupled Guidance for Sparse-View 4D Reconstruction

提出自校正耦合引导的稀疏视角4D高斯重建框架，用生成先验迭代提升渲染质量与效率。

[阅读原文](https://arxiv.org/abs/2610.35002)

## 内容

arXiv:2610.35002v1 Announce Type: new
Abstract: Sparse-view 4D reconstruction is highly under-constrained when only a few cameras are available. Generative priors can recover missing appearances, but video models are computationally impractical for iterative reconstruction, whereas single-view models produce temporally inconsistent pseudo-observations. Moreover, directly absorbing uncertain generative outputs into Gaussian optimization often creates redundant primitives and floating artifacts. To address these challenges, we propose DUET4D, a self-corrective coupled guidance framework for sparse-view 4D Gaussian splatting. The core of our approach is a self-corrective framework where the 4D representation guides generative prior for spatio-temporal consistent supervisions. We first construct sequential alignments from current Gaussian evidence to steer the latent restoration. Then we use Sequential Fidelity Resampling to lift generative supervisions into Gaussian space to selectively distinguish repeatedly supported primitives. The corrected representation then provides more reliable Gaussian evidence for the next restoration cycle. Extensive experiments demonstrate that DUET4D significantly improves rendering quality and rendering efficiency.
