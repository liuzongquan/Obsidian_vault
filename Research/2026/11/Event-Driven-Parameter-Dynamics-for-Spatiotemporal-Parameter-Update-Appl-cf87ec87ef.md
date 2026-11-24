---
title: "Event-Driven Parameter Dynamics for Spatiotemporal Parameter-Update Application in Deep Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30397"
tags: ["EPD", "参数更新", "事件驱动"]
---

# Event-Driven Parameter Dynamics for Spatiotemporal Parameter-Update Application in Deep Learning

提出事件驱动参数动态EPD，将候选更新生成与应用分离，在CIFAR-100仅释放少量坐标仍接近常规训练。

[阅读原文](https://arxiv.org/abs/2611.30397)

## 内容

arXiv:2611.30397v1 Announce Type: new
Abstract: Standard neural network training typically applies optimizer-generated update signals to model parameters at every iteration. This work introduces a spatiotemporal view of parameter updating and proposes Event-Driven Parameter Dynamics (EPD), which separates candidate-update generation from their application through an intermediate state with accumulation, event-triggered release, and reset. In a canonical coordinate-wise instantiation, accumulation produces temporal integration, release imposes a spatial budget, and reset separates successive inter-release intervals, while conventional dense updating is recovered as a boundary case. Across four model--optimizer configurations on CIFAR-100, EPD maintains final performance close to conventional training even when only a small fraction of coordinates are released at each step, including the 1\% regime. Matched-control experiments further show that temporal accumulation, state-dependent selection, and post-release reset each contribute to the observed behavior. Together, these results identify parameter-update realization as a controllable dimension of optimization and provide a concrete basis for studying its temporal and spatial organization separately from candidate-update generation.
