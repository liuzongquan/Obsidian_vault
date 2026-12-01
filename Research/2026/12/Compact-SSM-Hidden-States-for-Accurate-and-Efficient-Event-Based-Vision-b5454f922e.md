---
title: "Compact SSM Hidden States for Accurate and Efficient Event-Based Vision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38034"
tags: ["事件相机", "状态空间模型", "低功耗检测"]
---

# Compact SSM Hidden States for Accurate and Efficient Event-Based Vision

将事件包token压缩为紧凑SSM隐状态，在三个基准上精度提升0.72至9.92 AP且计算与能耗降低20倍。

[阅读原文](https://arxiv.org/abs/2611.38034)

## 内容

arXiv:2611.38034v1 Announce Type: cross
Abstract: Event cameras record brightness changes asynchronously, as a sparse stream of events. They offer high temporal resolution and low power consumption, which makes them a natural sensor for detecting moving objects. But accurately detecting objects in sparse events data is compute expensive. To address this problem, many methods first group the events from a short time interval into packets, i.e., image-like tensors that show where and when activity occurred. Processing packets densely keeps rich spatial context and thus gives high accuracy, but exchanging information across all spatial locations at every layer makes the energy cost high. Event-by-event methods instead update only a small part of the network per event. This keeps the energy cost low, but sacrifices accuracy. We combine the best of both worlds, achieving high accuracy and low energy cost. Our detector processes event packets, but first compresses their many spatial tokens into a few compact state-space model (SSM) hidden states. The main feature mixing runs only on these states, and the result is expanded back to every location to find objects. On three public benchmarks (Gen1, N-Caltech101 and DSEC), our detector improves accuracy over the strongest asynchronous baselines from 0.72 to 9.92 AP points, while using 20$\times$ less computation and estimated energy. This shows that compact SSM hidden states make accurate event-based detection energy-efficient.
