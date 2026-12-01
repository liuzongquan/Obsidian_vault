---
title: "TSD: Few-Step Video Diffusion with Temporal Subspace Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39940"
tags: ["TSD", "视频扩散", "时间子空间蒸馏"]
---

# TSD: Few-Step Video Diffusion with Temporal Subspace Distillation

提出时间子空间蒸馏TSD将视频潜变量分解为时间均值与零均值偏差，分别监督持久内容和时间变化，提升少步视频扩散。

[阅读原文](https://arxiv.org/abs/2611.39940)

## 内容

arXiv:2611.39940v1 Announce Type: new
Abstract: Reliable video generation is central to interactive applications and digital content creation. Although distribution matching distillation (DMD) enables few-step video generation, balancing visual fidelity with coherent motion remains challenging during prolonged training, and temporal variation may even collapse. We present Temporal Subspace Distillation (TSD), a general supervision framework designed to make better use of teacher knowledge during continued training. Our key idea is to decompose video latents into a temporal mean replicated across frames and zero-mean deviations. These components lie in orthogonal subspaces, enabling separate supervision of persistent visual content and temporal variation. Building on this decomposition, we introduce an identity anchor to transfer time-constant content from the teacher and one-sided deviation floors to penalize insufficient temporal variation in the student. We further extract motion saliency from the same teacher predictions to guide where variation is protected without prescribing a specific motion trajectory. Experiments show that TSD improves video quality over baseline methods, producing videos with high visual fidelity and coherent, plausible motion. TSD retains the student architecture and inference procedure and adds no inference cost. Project page: https://ingra14m.github.io/TSD-website/.
