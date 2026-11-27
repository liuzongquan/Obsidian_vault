---
title: "Interpretable and Accurate Hybrid Decision Trees with Selective Case-Based Splits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34887"
tags: ["混合决策树", "示例型分裂", "可解释性"]
---

# Interpretable and Accurate Hybrid Decision Trees with Selective Case-Based Splits

提出融合特征分裂与选择性示例分裂的混合决策树结构，在表格数据集上接近集成方法精度且树更浅。

[阅读原文](https://arxiv.org/abs/2611.34887)

## 内容

arXiv:2611.34887v1 Announce Type: cross
Abstract: Decision trees are among the most well-known interpretable models in Machine Learning. Over the years, a wide variety of strategies have been proposed to define split conditions within the greedy learning framework, aiming to guide instance routing and enhance predictive performance. These strategies range from axis-parallel and oblique splits based on feature values to proximity-based splits using exemplar instances and more complex hybrid approaches. However, no single method has emerged as universally superior. In this work, we present two key contributions to the construction of greedy decision trees. First, we propose a hybrid tree architecture that integrates both feature-based and case-based splits, allowing for heterogeneous splits throughout the tree. Second, we introduce a novel type of split that leverages a selective case-based approach: when a split is needed, our method searches for the most informative subset of features to define the split, effectively balancing the specificity of case-based methods with the simplicity of feature-based ones. Experiments on a diverse set of tabular datasets show that our method outperforms standard decision trees and achieves performance on par with ensemble methods, while producing shallow trees that retain or even improve predictive accuracy.
