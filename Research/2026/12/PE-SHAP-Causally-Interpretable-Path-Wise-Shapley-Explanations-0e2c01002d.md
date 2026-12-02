---
title: "PE-SHAP: Causally Interpretable Path-Wise Shapley Explanations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00527"
tags: ["PE-SHAP", "因果解释", "路径效应"]
---

# PE-SHAP: Causally Interpretable Path-Wise Shapley Explanations

提出PE-SHAP路径式Shapley分解，使各中介贡献可加，并在German Credit与COMPAS上演示。

[阅读原文](https://arxiv.org/abs/2612.00527)

## 内容

arXiv:2612.00527v1 Announce Type: new
Abstract: Shapley value-based explanations are widely used to attribute model predictions, but standard variants capture associative rather than causal relationships. Recent causally informed Shapley methods add a path-wise decomposition, but PW-SHAP's per-path values are built from conditional contrasts and need not add up to a total. We propose PE-SHAP, a Shapley-inspired path-wise decomposition built on the portion-eliminated effect. Per-mediator values sum to the portion of the effect eliminated by fixing all mediators at every sample; this total aggregates to the Natural Indirect Effect at the population level when the pre-treatment inputs are independent of the mediators under the reference intervention, and the value of a block of mediators matches the Path-Specific Effect of its path under additive separability and path exclusivity. We validate PE-SHAP analytically and through Monte-Carlo experiments on synthetic SCMs with known path effects, and demonstrate it on real-world fairness case studies using the German Credit and COMPAS datasets.
