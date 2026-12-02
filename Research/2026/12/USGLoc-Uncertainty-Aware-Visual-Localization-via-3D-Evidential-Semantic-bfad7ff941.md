---
title: "USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01170"
tags: ["USGLoc", "高斯泼溅", "视觉定位"]
---

# USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting

提出证据式视觉定位器USGLoc，用语义高斯地图传播不确定性，7Scenes平均误差0.83cm/0.26度并给出位姿协方差。

[阅读原文](https://arxiv.org/abs/2612.01170)

## 内容

arXiv:2612.01170v1 Announce Type: new
Abstract: Visual localization should estimate both camera pose and its uncertainty to enable principled fusion in Bayesian state estimators. Recent semantic 3D Gaussian Splatting (3DGS) localizers achieve high accuracy but return only point estimates, while uncertainty-aware mapping approaches quantify map reliability without performing localization. We present USGLoc, an evidential visual localizer that propagates map uncertainty throughout the localization pipeline and into the final pose estimate. USGLoc represents the environment with an evidential semantic Gaussian map, where each Gaussian stores a Dempster--Shafer belief over open-vocabulary semantics together with an explicit vacuity mass encoding epistemic uncertainty. Query observations are embedded in the same evidential space. Vacuity guides 2D--3D semantic matching, transforming retrieval ambiguity into multiple pose hypotheses, and further regulates correspondence selection and rendering residuals during pose refinement. A tempered Laplace approximation estimates the covariance of each refined hypothesis, producing a Gaussian-mixture posterior on $\mathrm{SE}(3)$ that is reduced to a single Gaussian for downstream filtering. Without an external pose prior, USGLoc achieves average localization errors of 0.83cm/0.26$^\circ$ on 7Scenes and 0.62cm/0.26$^\circ$ on 12Scenes. On the most confident queries in 7Scenes, USGLoc attains 0.30cm positional error, outperforming a strong scene-coordinate baseline ranked by PnP covariance (0.46cm). These results demonstrate that leveraging semantic map uncertainty improves both localization accuracy and pose uncertainty estimation.
