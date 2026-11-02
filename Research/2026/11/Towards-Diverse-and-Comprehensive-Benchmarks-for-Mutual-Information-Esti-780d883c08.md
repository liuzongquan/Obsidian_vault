---
title: "Towards Diverse and Comprehensive Benchmarks for Mutual Information Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.03487"
tags: ["互信息估计", "Copula", "基准测试"]
---

# Towards Diverse and Comprehensive Benchmarks for Mutual Information Estimation

提出Copula统一框架与两类测试族，系统评测非参数、变分与生成式互信息估计器，发现没有通用最优方法。

[阅读原文](https://arxiv.org/abs/2607.03487)

## 内容

arXiv:2607.03487v2 Announce Type: replace-cross
Abstract: Mutual information estimation is a central problem in machine learning and statistics; however, existing benchmarks typically evaluate estimators on simplified, low-dimensional distributions, leaving their performance on complex, realistic data largely unexplored. We address this gap with a comprehensive benchmarking framework grounded in a unified copula-theoretic perspective that subsumes existing benchmarks as special cases. Within this framework, we propose two complementary families of tests: a copula-first family that systematically varies ground-truth mutual information, dimensionality, and marginal complexity using synthetic and flow-based transformations; and a marginals-first family that couples real-world image data with controlled dependency structures, extending the classic same-class-pairing paradigm. We use this suite to extensively evaluate three classes of estimators: non-parametric, variational, and generative. Contrary to prevailing assumptions, our results indicate that there is no universal winner: each category can systematically outperform all other estimators under specific setups. By analyzing these cases, we identify fundamental estimation barriers and propose new tests that more effectively stress these specific limitations. We share the open source code at https://github.com/VanessB/mutinfo.
