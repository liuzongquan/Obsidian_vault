---
title: "SeeSE3: Emergence of 3D Space in Vision Features"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14228"
tags: ["SeeSE3", "SE(3)", "视觉特征"]
---

# SeeSE3: Emergence of 3D Space in Vision Features

探究视觉基础模型特征与SE(3)变换的关系，提出潜空间导航，可绕过显式三维重建预测视角变化。

[阅读原文](https://arxiv.org/abs/2607.14228)

## 内容

arXiv:2607.14228v2 Announce Type: replace-cross
Abstract: In this paper, we ask whether vision foundation models construct representations that reflect the structure of rigid motions in 3D Euclidean space. Unlike previous works that probe 3D awareness of vision features by regressing image-centric quantities such as depth or normals, we investigate the relation between the structure of the space of visual features and the group of Euclidean transformations $SE(3)$. We propose a set of probes to evaluate this relation from both topological and geometric perspectives: a mutual neighborhood metric that measures the alignment between feature neighborhoods and spatial topology, and a Poincar\'e Adapter to test the linear accessibility of the geometry of camera motion from latent displacements in static scenes. We show that self-supervised vision models, which, in principle, have not been trained with direct 3D supervision or active agency, possess latent subspaces in which feature differences are strongly correlated with relative camera motion in $SE(3)$, when probed with a lightweight adapter. Building on this insight we propose "Latent-Space Navigation", a proof of concept approach that predicts, by vector arithmetic in the latent space, the features of the view reached after a given camera motion, bypassing explicit 3D reconstruction. Our implementation is available at https://github.com/google-deepmind/seese3.
