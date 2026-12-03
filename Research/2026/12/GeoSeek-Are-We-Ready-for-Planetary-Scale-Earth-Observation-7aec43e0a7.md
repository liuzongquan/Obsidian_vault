---
title: "GeoSeek: Are We Ready for Planetary-Scale Earth Observation?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03873"
tags: ["GeoSeek", "地球观测", "基准数据集"]
---

# GeoSeek: Are We Ready for Planetary-Scale Earth Observation?

构建1万余对因果事件与GeoSeek基准，评测视觉语言模型在卫星档案中定位事件成因的能力。

[阅读原文](https://arxiv.org/abs/2612.03873)

## 内容

arXiv:2612.03873v1 Announce Type: new
Abstract: The Earth is a connected system: what is observed in one place is often shaped by events far away, days, months or years before. Satellites have recorded the planet for decades, but tracing these long-range links through their archives is still done by experts searching them manually, one incident at a time. We call this \emph{planetary search}: answering questions about events on Earth by searching its observation archives and \emph{reasoning} about where, when, and with which sensor to look. The records exist, but they are incomplete and heterogeneous; we locate, link and verify the events of 57 sources into 10{,}239 cause--effect pairs, spanning 8 effects and 17 cause types. Each event is tracked in space and time and each link attributed by its source or reliably verified. On this foundation, we define the GeoSeek task: given an observed effect, locate its cause. The GeoSeek benchmark evaluates solvers on the GeoSeek task over a test set of 1{,}019 pairs reviewed by two independent reviewers, in an interactive environment that serves the live archives of five satellite sensors. We evaluate a broad range of open and proprietary vision--language models alongside non-expert human solvers solve the same, and provide valuable insights regarding behaviors, challenges, and opportunities. Our dataset and benchmark is available at https://github.com/insait-institute/GeoSeek-interface.
