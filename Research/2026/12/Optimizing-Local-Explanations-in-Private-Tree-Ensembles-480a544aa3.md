---
title: "Optimizing Local Explanations in Private Tree Ensembles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40069"
tags: ["树集成", "差分隐私", "局部解释"]
---

# Optimizing Local Explanations in Private Tree Ensembles

研究差分隐私对树集成局部可解释性、成员推断防御与精度三者的相互影响。

[阅读原文](https://arxiv.org/abs/2611.40069)

## 内容

arXiv:2611.40069v1 Announce Type: cross
Abstract: Explainability, privacy and accuracy are three essential principles for achieving trustworthiness in AI systems. However, there exists an inherent conflict in achieving these principles simultaneously. In this research, inspired by the mechanistic interpretability approach for neural networks, we propose an explainability method that leverages intrinsic model components to build local post-hoc explanations for points of interest. We demonstrate the approach on tree-based ensemble models by applying multi-objective optimization objectives on the constituent decision trees using a combination of decision tree and rule properties. We study the effect of applying differential privacy and its impact on all three principles: local explainability, mitigation of membership inference attacks and accuracy. When using strong privacy guarantees, membership inference success rates are held at random guess and the local explanations maintain consistency with their non-private versions when larger number of trees are contained in the ensemble. Our proposed explanation consistency metrics enable the quantification of the drift in explanations in the presence of privacy enhancing technologies and are applicable to local and global explanation methods that use explicitly scoped rules.
