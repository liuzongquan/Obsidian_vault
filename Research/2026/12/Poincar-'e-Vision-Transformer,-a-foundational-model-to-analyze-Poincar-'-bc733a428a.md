---
title: "Poincar\\'e Vision Transformer, a foundational model to analyze Poincar\\'e maps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36115"
tags: ["Poincaré ViT", "物理基础模型", "预训练"]
---

# Poincar\'e Vision Transformer, a foundational model to analyze Poincar\'e maps

构建庞加莱映射专用视觉基础模型，用物理启发预训练并在真实哈密顿系统截面上迁移。

[阅读原文](https://arxiv.org/abs/2611.36115)

## 内容

arXiv:2611.36115v1 Announce Type: cross
Abstract: Much of the progress in physics rests on a scientist's ability to extract understanding from a diagnostic plot, yet scientific visualizations remain largely outside the reach of modern vision models. We introduce the Poincar\'e Vision Transformer, a foundation model trained to extract physical insight from Poincar\'e maps. These are among the most information-dense images in physics: a single picture captures the dynamics of a Hamiltonian system across an extended region of phase space. We recast the expert visual analysis of such maps as a set of image-to-image tasks, and introduce a physics-inspired pretraining for them: from a map built by following a set of initial conditions for a short time, the network predicts the map that the same initial conditions produce after a much longer evolution. We show that this pretraining yields better performance on the downstream tasks than either random initialization or the state-of-the-art masked-autoencoder pretraining used for vision models. Although trained entirely on randomly generated discrete symplectic maps, the model transfers to Poincar\'e sections of real Hamiltonian systems, from periodically driven one-dimensional systems to two-degree-of-freedom flows such as the H\'enon--Heiles system.
