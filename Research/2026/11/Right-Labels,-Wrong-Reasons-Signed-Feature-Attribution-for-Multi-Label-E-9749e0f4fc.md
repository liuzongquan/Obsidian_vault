---
title: "Right Labels, Wrong Reasons: Signed Feature Attribution for Multi-Label Explainability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22515"
tags: ["FLEX", "多标签解释", "特征归因"]
---

# Right Labels, Wrong Reasons: Signed Feature Attribution for Multi-Label Explainability

提出全局代理FLEX，在完整标签矩阵上拟合多标签Fisher LDA，为每个标签给出带符号特征归因，并可依据判别权重幅度标记可疑的正确预测。

[阅读原文](https://arxiv.org/abs/2611.22515)

## 内容

arXiv:2611.22515v1 Announce Type: cross
Abstract: When a multi-label classifier assigns the right labels, it may do so for the wrong reasons. Diffuse feature combinations may vary across classifier families and lack a dominant feature. This paper proposes FLEX (Fisher LDA Explainer), a global surrogate that fits a single direct multi-label Fisher LDA over the full binary label matrix, producing signed feature attribution lists for each label in a single coherent coordinate system. Across the evaluated benchmarks and classifier families, FLEX reproduces the black box's predictions with consistently high fidelity. Pooling covariance across labels outperforms a per-label alternative on most datasets, with the advantage growing largest where labels are numerous and positive examples are scarce. FLEX's fidelity-complexity Pareto curve is monotonically increasing, giving practitioners a predictable path to higher-fidelity explanations as more features are used, and its in-sample fidelity matches or leads Binary Relevance alternatives once a modest feature budget is allowed. The magnitude of each discriminant weight vector bounds its label's separability, flagging labels that may be predicted correctly for the wrong reasons. The evaluated classifiers largely agree on which predictions to make, but reach those decisions through different feature subsets when no single feature dominates.
