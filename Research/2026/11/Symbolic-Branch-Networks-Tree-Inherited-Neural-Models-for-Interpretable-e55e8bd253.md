---
title: "Symbolic Branch Networks: Tree-Inherited Neural Models for Interpretable Multiclass Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.01781"
tags: ["SBN", "决策树蒸馏", "可解释分类"]
---

# Symbolic Branch Networks: Tree-Inherited Neural Models for Interpretable Multiclass Classification

符号分支网络由决策树集合直接构造，29个多分类数据集平均准确率由84.0%升至87.9%。

[阅读原文](https://arxiv.org/abs/2507.01781)

## 内容

arXiv:2507.01781v3 Announce Type: replace-cross
Abstract: Symbolic Branch Networks (SBNs) are neural models whose architecture is derived directly from an ensemble of decision trees. Each root-to-parent-of-leaf decision path is mapped to a hidden neuron, while the matrices W1 (feature-to-branch) and W2 (branch-to-class) encode the structural relationships induced by the teacher ensemble. This provides an explicit correspondence between teacher branches and neural components, enabling feature-level and branch-level interpretation while retaining the flexibility of gradient-based optimization. The primary configuration studied in this work trains the teacher-derived feature-to-branch matrix W1 through gradient-based learning while keeping the branch-to-class matrix W2 fixed; this configuration is denoted SBN1,0. Across 29 multiclass tabular datasets, this configuration improves upon the teacher ensemble on 28 of 29 datasets, increasing mean accuracy from 84.0% to 87.9%. For reference, XGBoost and TabPFN achieve mean accuracies of 87.3% and 91.3%, respectively, on the same datasets. A one-sided Wilcoxon signed-rank test on dataset-level mean accuracies indicates a statistically significant improvement of SBN1,0 over the teacher ensemble (p=4.71x10-7). Beyond predictive performance, SBN provides an explicit structural basis for interpretation. Global feature importance can be derived from the teacher-induced feature-to-branch connectivity, while individual predictions can be traced to selected branch-neurons, their associated features, and their class contributions. An analysis across ten independently constructed teacher ensembles shows consistent predictions for a selected instance but only partial stability in its local feature rankings.
