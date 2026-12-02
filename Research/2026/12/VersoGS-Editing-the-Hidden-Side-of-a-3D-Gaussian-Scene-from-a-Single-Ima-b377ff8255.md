---
title: "VersoGS: Editing the Hidden Side of a 3D Gaussian Scene from a Single Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02267"
tags: ["VersoGS", "3DGS编辑", "隐藏面"]
---

# VersoGS: Editing the Hidden Side of a 3D Gaussian Scene from a Single Image

提出前馈模型VersoGS，将单视图2D编辑传播到3D高斯场景的隐藏面，编辑区PSNR提升3.7dB。

[阅读原文](https://arxiv.org/abs/2612.02267)

## 内容

arXiv:2612.02267v1 Announce Type: new
Abstract: 3D Gaussian Splatting (3DGS) scenes render in real time and are now edited as assets, most directly by editing one rendered view in a 2D image editor. However, one edited view shows only part of the edit. The view hides the far side of the object and does not show whether identical objects elsewhere in the scene should change. Most existing single-image editors fit the scene to views derived from the edit and do not reach hidden surfaces, whereas methods that spread the edit by appearance reach hidden surfaces but also recolor the background. Even so, the view also marks where the edit stops, because every pixel that the user saw and kept unchanged shows a surface that the edit does not reach. We present VersoGS, a feed-forward model that compares every Gaussian with the Gaussians under changed and unchanged pixels and predicts its new color in three stages. The edit scope selects the Gaussians of the edited object, including its hidden side. The color transfer carries a local color map from the changed pixels to these Gaussians. An optional instance propagation extends the edit to hidden copies only when no visible copy keeps its color. Once a scene is encoded, an edit from any view takes about two seconds, without optimization or rendering. On VersoBench, a new benchmark with ground truth for hidden surfaces, VersoGS raises the peak signal-to-noise ratio inside the edited region by 3.7 dB over the best of ten baselines that take a single edited view. On repeated objects, the instance propagation lowers the color error on hidden copies by a third and changes only 2% of the background.
