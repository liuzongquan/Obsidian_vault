---
title: "Exact Evaluation and Optimization of the G-Criterion for Categorical Experimental Design: An Integer Programming Approach"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 65
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02634"
tags: ["G准则", "实验设计", "整数规划"]
---

# Exact Evaluation and Optimization of the G-Criterion for Categorical Experimental Design: An Integer Programming Approach

给出类别实验设计G准则的紧凑整数规划精确评估方法与最优设计求解算法。

[阅读原文](https://arxiv.org/abs/2612.02634)

## 内容

arXiv:2612.02634v1 Announce Type: cross
Abstract: Computer experiments with many qualitative factors are usually designed with geometric criteria, such as the smallest pairwise Hamming distance between runs, because the statistical criterion these criteria stand in for has been regarded as too expensive to compute. We study that statistical criterion directly. For a Gaussian process surrogate with the exchangeable categorical kernel, the $G$-criterion of a design is the largest posterior predictive variance over the whole input space, and $G$-optimal design is a min--max integer program whose inner maximization ranges over every point of the space. We give a compact integer programming formulation of the inner maximization whose size grows with the number of runs and factors but not with the size of the space, and a certificate that remains valid under coefficient quantization and solver time limits. With a mixed-integer encoding, it certifies the criterion of ten-run designs on spaces of up to $3.9\times10^8$ points, usually within seconds. The inner program serves as an exact separation oracle for the outer min--max problem. On small spaces, a constraint generation algorithm built on this oracle computes certified $G$-optimal designs. On large spaces, it scores a multi-start exchange heuristic exactly and is paired with a closed-form spectral lower bound. The exact computations answer three practical questions. First, geometric criteria rank designs well but often fail to identify the best one: following the maximin rule gives up a median of 4.9\% of attainable worst-case variance and up to 241\%. Second, the exchange heuristics used in practice can stop far from the optimum; with several restarts, they reach it on most small instances. Third, a high worst-case variance at the starting design does not by itself justify stopping, while the spectral bound does.
