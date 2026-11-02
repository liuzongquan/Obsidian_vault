---
title: "Rethinking Asymmetry in Self-Supervised 3D Geometry Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42092"
tags: ["3D几何", "视图密度", "表示空间"]
---

# Rethinking Asymmetry in Self-Supervised 3D Geometry Learning

将自监督3D几何的不对称性施加在表示空间，并利用稀疏稠密视图对齐，提升深度与位姿估计。

[阅读原文](https://arxiv.org/abs/2610.42092)

## 内容

arXiv:2610.42092v1 Announce Type: new
Abstract: Self-supervised learning relies on asymmetry between what a model observes and what it must explain. Recent methods learn 3D geometry from unposed images by predicting cameras and scene structure, then rendering held-out views. To avoid trivial solutions, they impose this asymmetry in the input space, restricting how views interact through separate branches or masked attention. We revisit this design with geometric accuracy, rather than rendering quality, as the main objective. When a held-out view lies between context views, the context already constrains the geometry it observes. We therefore impose the asymmetry in the 3D representation space, excluding held-out views only from the reconstructed scene while a shared backbone uses all views for correspondence. This improves depth and pose estimation over input-space designs. We further exploit view density: sparse and dense observations depict the same scene but provide different amounts of correspondence. Aligning sparse-context features with dense-context features supplies a geometric training signal alongside rendering, without a pretrained geometric teacher. We additionally align features with a frozen vision foundation model, which brings further gains. None of these signals requires geometric annotation, and the resulting model improves geometry estimation over prior self-supervised methods. Controlled experiments isolate the contribution of each component, and self-supervised pretraining also improves subsequent supervised training.
