---
title: "Text Rationalization for Robust Causal Effect Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.05373"
tags: ["CATR", "文本因果", "倾向得分"]
---

# Text Rationalization for Robust Causal Effect Estimation

提出CATR，稀疏化文本调整表示以缓解倾向得分极端与方差膨胀问题。

[阅读原文](https://arxiv.org/abs/2512.05373)

## 内容

arXiv:2512.05373v2 Announce Type: replace-cross
Abstract: Recent advances in natural language processing have enabled the increasing use of text data in causal inference, particularly for confounding adjustment in treatment effect estimation. Although high-dimensional text can encode rich contextual information, it also poses unique challenges for causal identification and estimation. In particular, the positivity assumption, which requires sufficient treatment overlap across confounder values, is often violated at the observational level, when massive text is represented in feature spaces. Redundant or spurious textual features inflate dimensionality, producing extreme propensity scores, unstable weights, and inflated variance in effect estimates. We address these challenges with Confounding-Aware Token Rationalization (CATR), a framework that learns a sparse adjustment representation of the text using a residual-independence diagnostic to encourage the preservation of confounding information for unconfoundedness. By discarding irrelevant texts while retaining key signals, CATR mitigates observational-level positivity violations and stabilizes downstream causal effect estimators. Semi-synthetic experiments demonstrate improved causal effect accuracy and stability, and a real-world MIMIC-III study shows improved empirical overlap and estimator stability. Together, they illustrate the effectiveness and interpretability of our proposed method.
