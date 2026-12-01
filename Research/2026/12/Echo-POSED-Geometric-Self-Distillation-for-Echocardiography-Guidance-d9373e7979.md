---
title: "Echo-POSED: Geometric Self-Distillation for Echocardiography Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02634"
tags: ["Echo-POSED", "超声心动图", "自蒸馏"]
---

# Echo-POSED: Geometric Self-Distillation for Echocardiography Guidance

提出自监督的超声探头引导框架Echo-POSED，通过几何自蒸馏学习心尖视图引导，旋转误差8.6度。

[阅读原文](https://arxiv.org/abs/2606.02634)

## 内容

arXiv:2606.02634v2 Announce Type: replace-cross
Abstract: Echocardiographic probe guidance typically relies on expert annotations or tracked probe trajectories, which limits the use of routinely acquired data for training. We introduce Echo-POSED (Echocardiography POse learning via SElf-Distillation), a self-supervised framework for real-time echocardiography guidance toward apical views that recommends probe adjustments directly from two-dimensional ultrasound images. During training, two-dimensional views are resliced from three-dimensional videos under known probe perturbations, and geometric self-distillation enforces equivariance to probe motion while maintaining invariance to cardiac phase. Trained on the EchoXFlow dataset, Echo-POSED learns a stable anatomical representation across patients and maintains geometric consistency under virtual probe perturbations on held-out data and four external public datasets spanning multiple vendors. On the held-out data, the mean absolute error during a rotation-only sweep about the beam axis was 8.6 degrees. In simulated guidance against a method trained on expert annotations, Echo-POSED was better on two datasets, worse on one, and not significantly different on two. Across all 3,015 attempts on the external datasets, two view classifiers recognised the requested view in 72-77%. We publicly release our model code, model weights, and the manual annotations we created for evaluation: https://github.com/Ahus-AIM/Echo-POSED
