---
title: "Conditional Flow Models Convert Epistemic Uncertainty into Apparent Aleatoric Variance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29172"
tags: ["条件流模型", "认知不确定性", "方差高估"]
---

# Conditional Flow Models Convert Epistemic Uncertainty into Apparent Aleatoric Variance

揭示条件流模型把拟合认知不确定性转化为表观偶然方差，方差随训练与数据增加而下降，并用于构造高覆盖预测集。

[阅读原文](https://arxiv.org/abs/2610.29172)

## 内容

arXiv:2610.29172v1 Announce Type: cross
Abstract: Conditional Flow Models (CFMs) are increasingly being used in place of deterministic predictors across machine learning, including for tasks that were classically formulated as regression. Given their success in such tasks, we ask the question: what useful information do the conditional distributions produced by CFMs carry beyond what a point predictor would provide?
We identify a systematic phenomenon: in many natural regimes, CFM samples routinely have larger variance than the true conditional distribution, even in nearly deterministic regression problems. This effect is most pronounced where the model has not resolved the dependence on the conditioning variable, and thus the additional variance can be viewed as converting epistemic uncertainty in fitting the ground truth conditional distribution into apparent aleatoric variance in the generated samples. Through controlled synthetic and real-data experiments, and comparisons with explicit smoothing estimators, we show that the induced variance tracks model underfitting of complex or hard-to-fit targets, and decreases with additional training or data. We provide a theoretical account of the phenomenon in a simplified setting and demonstrate a consequent practical use-case of conditional flow-matching: designing high-coverage predictive sets that cover the ground-truth regression target.
