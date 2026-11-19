---
title: "Toward Out-of-Distribution Generalization in Neural AC Power Flow"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23729"
tags: ["潮流计算", "OOD泛化", "图神经网络"]
---

# Toward Out-of-Distribution Generalization in Neural AC Power Flow

系统评估物理损失、多电网训练与扰动增强对神经AC潮流模型零样本迁移到500节点系统的影响。

[阅读原文](https://arxiv.org/abs/2611.23729)

## 内容

arXiv:2611.23729v1 Announce Type: cross
Abstract: Growing uncertainty in power system operations from renewables integration, extreme weather, and data center loads challenges the reliability of traditional power flow solvers at scale. Machine learning-based proxies are a potentially promising alternative, but the prohibitive cost of generating training data for large grids makes out-of-distribution generalization a key capability for deployment; currently, models trained on small grids lack that capability. In this work, we systematically evaluate how physics-informed losses, multi-grid training, and perturbation-based data augmentation improve the zero-shot transfer of three graph neural network-based power flow models from smaller systems to a larger, unseen 500-bus system. We find that (1) physics-informed losses improve transfer relative to purely supervised objectives; (2) multi-grid training on smaller systems matches the best single grid but does not close the gap to target-grid training; (3) perturbation-based augmentation on edge attributes improves transfer by up to 54.6%; and (4) random line/generator dropout does not consistently improve performance.
