---
title: "JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39801"
tags: ["JADE", "次表面散射", "可重光照"]
---

# JADE: Translucency Needs a Medium -- Editable Subsurface Scattering on Radiant Foam

在多视角多光照下重建包围可编辑散射介质的表面，实现光视角无关的半透明编辑。

[阅读原文](https://arxiv.org/abs/2611.39801)

## 内容

arXiv:2611.39801v1 Announce Type: cross
Abstract: Editing a captured object's translucency requires modeling how light travels inside it. Relightable Gaussian splatting methods learn subsurface appearance without recovering a light- and view-independent interior. We propose JADE, which reconstructs a reflecting surface enclosing an editable scattering medium from multi-view, multi-light images. We simulate light transport in the volumetric representation that renders it, a Radiant Foam. Optical constants independent of light and view let us edit translucency without retraining. After fixing the physical model, a learned correction captures unexplained appearance. Under unseen lights, JADE relights real captures as accurately as state-of-the-art Gaussian methods, and unlike them, its medium is editable: edits of the recovered extinction follow reference renders, while scaling the scattering parameters of a Gaussian baseline does not.
