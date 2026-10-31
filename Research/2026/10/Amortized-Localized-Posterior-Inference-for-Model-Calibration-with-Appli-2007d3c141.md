---
title: "Amortized Localized Posterior Inference for Model Calibration with Application to an Ocean Turbulence Closure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37731"
tags: ["局部后验", "归一化流", "模型校准"]
---

# Amortized Localized Posterior Inference for Model Calibration with Application to an Ocean Turbulence Closure

论文用按上下文加权的局部后验和归一化流进行模型校准，并在海洋湍流闭合中降低温度与流速误差。

[阅读原文](https://arxiv.org/abs/2610.37731)

## 内容

arXiv:2610.37731v1 Announce Type: new
Abstract: Model discrepancy may prevent a single calibration parameter from reproducing a physical response across the context domain. In addition, uncertainties in observations and contexts affect calibration and must be accounted for and quantified. We construct a family of localized posteriors by weighting observation likelihoods according to their proximity to a target context. Gaussian localization weights incorporate context uncertainty through covariance inflation, with reflection at domain boundaries and an optional correction for uneven context sampling. A conditional normalizing flow approximates the family of posteriors through amortized variational inference. Integrating the localized posteriors under a prescribed context measure gives the marginalized parameter distribution. In a twin experiment with the Branin-Hoo model, we compare global and localized inference under uniform and skewed context distributions. Localization reduces the reported aggregate predictive errors relative to the global posterior. An application to the k-$\epsilon$ turbulence closure in a single-column ocean model, with atmospheric surface forcing as context, shows that localized posterior calibration reduces temperature and zonal-velocity errors relative to deterministic and global-posterior calibration. Both twin experiments are constructed to admit local compensation.
