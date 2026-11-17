---
title: "Pretty Linear Liars: Unregularized Probes Favor Intervention-Unfaithful Features"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20371"
tags: ["线性探针", "可解释性", "Llama-2-7B"]
---

# Pretty Linear Liars: Unregularized Probes Favor Intervention-Unfaithful Features

证明无正则OLS探针会放大低方差虚假方向，实验显示适度岭正则提升干预忠实度。

[阅读原文](https://arxiv.org/abs/2611.20371)

## 内容

arXiv:2611.20371v1 Announce Type: cross
Abstract: Linear probing is a common technique in mechanistic interpretability despite the fact that the decodability of a given feature does not necessarily imply the network uses that feature. Intervention faithfulness, not merely decodability, is the appropriate criterion for whether a feature serves a defined active role in the model. Meanwhile, probe regularization has been used for feature discovery, but the impact of regularization on feature causality remains unclear. We study probe regularization systematically, starting with unregularized ordinary least squares (OLS) regression and considering increasing amounts of regularization via ridge regression. We show theoretically that OLS probes amplify low-variance directions in activation space that have spurious correlations with the target feature, whereas regularization reduces influence from these directions. Empirically, we find in a toy transformer and Llama-2-7B that intervention faithfulness increases up to a point, and then decreases again, and that the optimal regularization strength leads to features bearing striking similarity (in both direction and variance) to those learned by optimizing for intervention outcomes directly. Together, these results provide mechanistic justification for regularizing regression probes.
