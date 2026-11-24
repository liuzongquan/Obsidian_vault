---
title: "FlexGaze: Weakly Supervised Gaze Estimation at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30012"
tags: ["FlexGaze", "视线估计", "弱监督"]
---

# FlexGaze: Weakly Supervised Gaze Estimation at Scale

FlexGaze用自动伪标签在324万头部实例上弱监督预训练3D视线估计，泛化到八个基准。

[阅读原文](https://arxiv.org/abs/2611.30012)

## 内容

arXiv:2611.30012v1 Announce Type: new
Abstract: Most gaze estimation models are trained on data collected using specialized equipment. The limited diversity of subjects, scenes, and head poses in these datasets hinders generalization to new conditions. We present FlexGaze, a family of 3D gaze estimators pretrained with weak supervision from gaze labels (pseudo-labels) automatically generated from in-the-wild images. We use off-the-shelf models to predict 2D gaze targets and scene depth, then combine these predictions to generate 3D gaze labels for approximately 3.24 million head instances. At inference, FlexGaze predicts gaze from a head crop alone and can handle profile and rear views without requiring face detection or head pose estimation. We use data augmentation during training to improve robustness to variations in crop position and scale. Pretrained using only these generated gaze labels, FlexGaze generalizes to unseen benchmarks. After supervised fine-tuning on public gaze datasets, we evaluate FlexGaze on eight benchmarks under a unified evaluation protocol. Our models match or outperform publicly available gaze estimators with several times as many parameters on most benchmarks. We release our dataset of generated gaze labels, all trained models, and code via https://github.com/ihp-lab/FlexGaze.
