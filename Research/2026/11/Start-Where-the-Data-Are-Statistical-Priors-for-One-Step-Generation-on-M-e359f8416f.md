---
title: "Start Where the Data Are: Statistical Priors for One-Step Generation on Manifolds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31856"
tags: ["流形生成", "统计先验", "一步生成"]
---

# Start Where the Data Are: Statistical Priors for One-Step Generation on Manifolds

提出流形数据统计先验与后验耦合，改善一步生成器在球面、环面和SO(3)上的表现。

[阅读原文](https://arxiv.org/abs/2611.31856)

## 内容

arXiv:2611.31856v1 Announce Type: cross
Abstract: Fast generation on manifolds is important for scientific applications such as protein design, yet existing one-step generators often produce spurious samples in low-density gaps between data modes. Our analysis highlights the mismatch between uniform noise and concentrated data, motivating a statistical prior that captures the data's coarse structure. We first estimate this prior by fitting mixtures of tangent-space Gaussians through geometry-aware moment matching. However, independent noise-data pairing can still connect different modes and weaken the benefit of the fitted prior. We therefore introduce posterior coupling, which samples a latent component conditioned on each data point and draws its paired noise from that component. To extend this approach to long torsion-angle chains, where full-covariance mixtures become costly, we use a hidden Markov prior to model sequential dependence with shared parameters. The resulting framework plugs into existing one-step training pipelines while retaining the generator architecture, training objective, and single network evaluation at inference. Experiments on spheres, tori, and SO(3) demonstrate substantial improvements across multiple generators, reducing distributional error by up to $125\times$ and the protein Ramachandran outlier rate from 12.1% to 0.55%.
