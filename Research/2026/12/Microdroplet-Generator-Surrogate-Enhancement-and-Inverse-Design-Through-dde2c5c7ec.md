---
title: "Microdroplet Generator Surrogate Enhancement and Inverse Design Through an Uncertainty-Guided Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06464"
tags: ["微流控", "代理模型", "逆向设计"]
---

# Microdroplet Generator Surrogate Enhancement and Inverse Design Through an Uncertainty-Guided Framework

结合不确定性引导的代理模型增强与粒子群逆向设计，微液滴直径预测落在0-3%误差内的比例近乎翻倍。

[阅读原文](https://arxiv.org/abs/2611.06464)

## 内容

arXiv:2611.06464v2 Announce Type: replace-cross
Abstract: Microfluidic droplet generation is critical for many applications, yet efficient device design in high-dimensional parameter spaces remains computationally prohibitive due to complex multiphase flow dynamics. This work presents a unified methodology that couples adaptive surrogate refinement with simulation-driven inverse design. High-fidelity Volume-of-Fluid simulations provide ground-truth data, while neural network ensembles predict flow regimes and droplet diameters. Ensemble-based uncertainty quantification identifies epistemic uncertainty using consensus levels for regime classification and the coefficient of variation for diameter prediction, revealing that uncertainty concentrates near regime transition boundaries where physics is highly sensitive to parameter perturbations. A physics-informed enrichment strategy targets these critical zones and addresses class imbalances by deploying additional targeted simulations and retraining the surrogates forming the ensembles. A framework that integrates Particle Swarm Optimization for constrained inverse design, balancing accuracy with predictive confidence and physical consistency is therefore proposed. Validation on independent test datasets demonstrates that the enriched ensembles achieve higher accuracy, with the fraction of predictions within the 0-3 percent error range on droplet diameter nearly doubling, and high-error cases (above 10 percent) dropping substantially. The inverse design procedure reliably identifies physically realizable configurations meeting target droplet sizes. This approach significantly reduces computational costs while ensuring reliable predictions, offering a transferable framework for optimizing complex microfluidic systems.
