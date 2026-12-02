---
title: "Canonical Variates in Wasserstein Metric Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2405.15768"
tags: ["OTAF", "Wasserstein", "典型变量"]
---

# Canonical Variates in Wasserstein Metric Space

提出OTAF目标，在Wasserstein空间做监督典型变量分析，并用于单细胞分类评估。

[阅读原文](https://arxiv.org/abs/2405.15768)

## 内容

arXiv:2405.15768v3 Announce Type: replace-cross
Abstract: We introduce supervised canonical-variate analysis for distribution-valued observations, where each subject is represented by a probability distribution rather than a single feature vector. We propose the Optimal Transport And Fisher-ratio (OTAF) objective to learn a low-dimensional projection of the ambient feature space by maximizing a Fisher ratio of between-class to within-class variation based on Wasserstein distances. We consider both empirical measures with the 2-Wasserstein distance and fitted Gaussian mixture models (GMMs) with the Minimized Aggregated Wasserstein (MAW) distance. Using the envelope theorem, we derive the objective's gradient and develop a safeguarded gradient-ascent method with a conditional first-order convergence guarantee. We also investigate spectral methods for finding promising starting points by constructing upper bounds on squared Gaussian Wasserstein distances that are quadratic in the projection matrix. We establish bounds relating distribution-estimation error to errors in the Fisher ratio and, under additional assumptions, its maximizing subspace. The analysis distinguishes these estimation effects from optimization error and differences between the Wasserstein and MAW objectives. Controlled simulations and three single-cell applications assess objective values, runtime, initialization sensitivity, and downstream classification performance. The applications demonstrate that OTAF can improve classification in fewer dimensions, with benefits depending on the representation, retained dimension, and downstream classifier.
