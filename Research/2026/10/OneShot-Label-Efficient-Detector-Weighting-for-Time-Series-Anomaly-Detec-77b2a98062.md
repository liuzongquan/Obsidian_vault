---
title: "OneShot: Label-Efficient Detector Weighting for Time Series Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16219"
tags: ["OneShot", "时间序列异常", "检测器加权"]
---

# OneShot: Label-Efficient Detector Weighting for Time Series Anomaly Detection

提出OneShot用单个已确认异常为检测器池加权，在152个单变量和73个多变量序列上超过基线。

[阅读原文](https://arxiv.org/abs/2610.16219)

## 内容

arXiv:2610.16219v1 Announce Type: new
Abstract: Time series (TS) anomaly detection (AD) lacks a universal detector, with the best choice determined by the series rather than by the algorithm. Existing methods therefore either select one detector for each series or average a pool of them. However, both assume that no label ever arrives, while a deployed monitor does receive them, since an operator confirms the alarms it raises. In this paper, we propose ONESHOT, which uses a single confirmed anomaly to weight the pool rather than to choose one detector from it. Specifically, we score each detector on the confirmed anomaly, and those scores become the weights of a soft mixture over the whole pool. We show that a single confirmed anomaly is enough to come close to the best detector for the series. Across 152 univariate and 73 multivariate series, ONESHOT outperforms the strongest single detector, averaging the whole pool, and even picking the best detector on the confirmed event. Code is available at: https://github.com/seunghan96/one\_shot.
