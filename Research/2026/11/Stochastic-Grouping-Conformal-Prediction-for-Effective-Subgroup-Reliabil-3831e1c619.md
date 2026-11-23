---
title: "Stochastic Grouping Conformal Prediction for Effective Subgroup Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11957"
tags: ["SGCP", "共形预测", "子群可靠性"]
---

# Stochastic Grouping Conformal Prediction for Effective Subgroup Reliability

提出随机分组共形预测SGCP，学习随机分组映射共享校准信息，在保持覆盖保证同时缩小子群覆盖差距。

[阅读原文](https://arxiv.org/abs/2610.11957)

## 内容

arXiv:2610.11957v3 Announce Type: replace-cross
Abstract: Conformal prediction offers a distribution-free coverage guarantee, making it especially attractive for clinical applications. Standard conformal prediction, however, provides such guarantees only at the population level, and its prediction sets can exhibit coverage disparities across clinically important subgroups. A natural remedy is to calibrate within predefined groups. However, this can require access to sensitive subgroup attributes and is prone to a worst-group bottleneck: protecting the most difficult subgroup can inflate prediction sets for all, increasing cognitive burden on decision makers. To this end, we propose Stochastic Grouping Conformal Prediction (SGCP), a conformal framework for subgroup-reliable uncertainty quantification. It learns a stochastic grouping map that allows each sample to draw calibration information from others with similar calibration behavior, yielding a local score law that boosts reliability across subpopulations. We prove that SGCP retains the standard coverage guarantee. Experiments on synthetic and real-world benchmarks show that it consistently reduces subgroup coverage gaps while achieving smaller or comparable prediction set sizes relative to existing baselines.
