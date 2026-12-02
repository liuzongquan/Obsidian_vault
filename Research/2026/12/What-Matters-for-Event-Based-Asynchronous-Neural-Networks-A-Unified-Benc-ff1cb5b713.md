---
title: "What Matters for Event-Based Asynchronous Neural Networks? A Unified Benchmark and An Empirical Study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00784"
tags: ["OpenEVA", "事件相机", "异步网络"]
---

# What Matters for Event-Based Asynchronous Neural Networks? A Unified Benchmark and An Empirical Study

发布OpenEVA统一基准，发现事件异步网络精度差距主要来自空间与时间上下文，改进后mAP提升且算力降3倍以上。

[阅读原文](https://arxiv.org/abs/2612.00784)

## 内容

arXiv:2612.00784v1 Announce Type: new
Abstract: Event cameras provide microsecond-latency visual data at the sensor level. Event-based asynchronous neural networks (EVANNs) bring this low-latency advantage to deep learning by exploiting the sparsity of events for efficient event-by-event inference. Despite low latency, existing EVANNs still lag behind dense neural networks in accuracy. What limits their accuracy remains poorly understood. Existing EVANNs improve accuracy by introducing new asynchronous operators alongside other designs, making it difficult to attribute gains to specific design choices. Moreover, inconsistent evaluation protocols hinder further study. To address this, we first present OpenEVA, a unified benchmark that standardizes accuracy evaluation, and enables direct comparison of latency using C++ recurrent implementations on the same CPU. Based on this, we conduct controlled experiments to disentangle the effect of asynchronous operators from those of other design choices. Our results show that much of the accuracy gap between existing EVANNs stems from the spatio-temporal context, with spatial context from architecture and temporal context from input, while operator affects consistently on efficiency. Based on these findings, we improve SSLA-Det by adjusting only the architecture and input, reaching 0.466, 0.387, and 0.229 mAP on Gen1, DSEC-Detection, and PKU-DAVIS-SOD, surpassing the previous best asynchronous method in accuracy with $>$3$\times$ lower computational cost, narrowing the accuracy gap to dense methods by $>$40\%. Code will be released.
