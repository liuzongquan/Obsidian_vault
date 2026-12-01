---
title: "Geometric Topology for Multi-Site Uncertainty Aware Prediction of Body Mass Index from Structural MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41344"
tags: ["Darboux标架", "BMI预测", "结构MRI"]
---

# Geometric Topology for Multi-Site Uncertainty Aware Prediction of Body Mass Index from Structural MRI

提出基于Darboux标架特征与动态融合的多站点MRI体重指数预测及不确定性量化。

[阅读原文](https://arxiv.org/abs/2611.41344)

## 内容

arXiv:2611.41344v1 Announce Type: new
Abstract: Quantitative neuroimaging methods, such as structural magnetic resonance imaging (sMRI), aim to extract anatomical phenotypes by estimating volume, cortical thickness, and topological measures (mean and Gaussian curvature) from gray and white matter. However, these scalar measures do not capture the direction of cortical folding patterns in the brain, and the corresponding methods lack uncertainty quantification body mass index (BMI) prediction in patient data from multi-site, limiting the reliability and usability needed for clinical translation. Cortical folding is related to brain functional organization, but quantifying its 3D geometry requires mathematical tools beyond volume and thickness.Consequently, the proposed computational framework in this work makes two novel contributions. First, we introduce geometry-based directional localized Darboux frame features (DFF) from 3D sMRI meshes that encode the direction of cortical folding, which scalar measures miss. Second, we propose a dynamic fusion layer that integrates disentangled semantic representations (DSR) from multi-site sMRI and DFF followed by multi-site uncertainty quantification. We evaluate the proposed framework on data from three independent sites, with a total of 1205 subjects and an imbalanced distribution across BMI groups. Our method outperforms re-weighting loss baselines, conventional features in performance comparison, and leave-one-site-out uncertainty quantification. In addition, we identify specific brain regions across all sites correlating with the BMI group, along with their associated uncertainty.
