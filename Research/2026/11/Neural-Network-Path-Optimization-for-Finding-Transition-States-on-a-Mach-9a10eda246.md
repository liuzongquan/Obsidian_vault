---
title: "Neural Network Path Optimization for Finding Transition States on a Machine Learned Potential"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22272"
tags: ["Popcornn", "过渡态搜索", "机器学习势"]
---

# Neural Network Path Optimization for Finding Transition States on a Machine Learned Potential

提出Popcornn框架，在机器学习势上优化连续神经网络路径并配自适应数值积分，在数千有机反应上比NEB与增长串方法找到更多正确过渡态。

[阅读原文](https://arxiv.org/abs/2611.22272)

## 内容

arXiv:2611.22272v1 Announce Type: cross
Abstract: Transition states govern chemical reaction rates and outcomes, yet locating them remains a central challenge in computational chemistry. Double-ended search methods find transition states given reactant and product structures, but generally rely on discretized path representations developed for density functional theory, where potential energy surface evaluations are expensive. Machine learned interatomic potentials (MLIPs) dramatically reduce this cost and leverage automatic differentiation to access higher-order derivatives efficiently. We introduce Popcornn, a framework to find transition states by optimizing continuous neural network paths atop an MLIP with a parallelized adaptive numerical integrator. This combination eliminates path discretization artifacts, reduces hyperparameter sensitivity, and enables non-local optimization to overcome local features using second-order potential-energy-surface information. Popcornn consistently recovers more correct transition states than standard methods such as nudged elastic band and growing string, across MLIPs on thousands of organic reactions, establishing it as a robust, automation-ready method for high-throughput transition state search. Popcornn's infrastructure is flexible in path objective, integration strategy, and optimization algorithm, making it a practical tool and platform for investigating open questions in MLIP-based path optimization.
