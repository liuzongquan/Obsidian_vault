---
title: "Active Learning for Gaussian Process Regression Under Self-Induced Boltzmann Weights"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10654"
tags: ["主动学习", "高斯过程", "Boltzmann权重"]
---

# Active Learning for Gaussian Process Regression Under Self-Induced Boltzmann Weights

提出AB-SID-iVAR采集函数，在未知自诱导Boltzmann权重下学习函数并给出误差保证。

[阅读原文](https://arxiv.org/abs/2605.10654)

## 内容

arXiv:2605.10654v2 Announce Type: replace-cross
Abstract: We consider the active learning problem where the goal is to learn an unknown function with low prediction error under an unknown Boltzmann distribution induced by the function itself. This self-induced weighting arises naturally in problems such as potential energy surface (PES) modeling in computational chemistry,
yet poses unique challenges as the target distribution is unknown and its partition function is intractable. We propose \texttt{AB-SID-iVAR}, a Gaussian Process-based acquisition function that approximates the intractable Bayesian target distribution in closed form while avoiding partition function estimation, and is applicable to both discrete and continuous input domains. We also analyze a Thompson sampling alternative (\texttt{TS-SID-iVAR}) as a higher variance Monte Carlo variant. Despite the unknown target, under mild conditions, we establish that the terminal prediction error vanishes with high probability, and provide a tighter average-case guarantee. We demonstrate consistent improvements over existing approaches in this setting on synthetic benchmarks and real-world PES modeling and drug discovery tasks. Our code is available at https://github.com/TsingQAQ/SIDAL
