---
title: "Evidence or Marginal? What Moment-Vector Propagation Computes in Polynomial Density Neurons"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12339"
tags: ["多项式密度神经元", "贝叶斯更新", "矩传播"]
---

# Evidence or Marginal? What Moment-Vector Propagation Computes in Polynomial Density Neurons

证明两类矩向量传播公式分别对应虚拟证据贝叶斯更新与Jeffrey规则边缘替换。

[阅读原文](https://arxiv.org/abs/2611.12339)

## 内容

arXiv:2611.12339v1 Announce Type: cross
Abstract: When a neuron's input is lost, or known through a belief $q$, what should it output? For a neuron storing a joint polynomial density $N$ with input density $D$, two formulas compete. $p\_\mathrm{CD}=E\_q[N]/E\_q[D]$ costs one matrix-vector product; Hierarchical Correlation Reconstruction introduces it as a constant-denominator approximation to $p\_\mathrm{EU}=E\_q[N/D]$. For a density model both are exact answers to different questions: $p\_\mathrm{CD}$ is Bayesian updating with the belief as virtual evidence; $p\_\mathrm{EU}$ installs the belief as a new marginal (Jeffrey's rule). With a missing input $p\_\mathrm{CD}$ returns the model's conditional; $p\_\mathrm{EU}$ generally does not. This post hoc reading is proved, and illustrated outside the pair family up to $k=8$ inputs; it has no pre-registered test, only one exploratory real-data pilot. Post hoc, closed forms fall within a factor 2 of all 112 measured gaps, and negative density begins near input correlation $1/k$. In a pre-registered synthetic study (up to 32 inputs), 5 of 15 hypotheses are supported, 2 inconclusive and 8 not supported, including all three on transfer beyond equicorrelated Gaussians. Post hoc, where $p\_\mathrm{EU}$ is defined, truncation usually outweighs the gap for Beta beliefs in pair neurons; triple neurons under flat and data beliefs are exceptions.
