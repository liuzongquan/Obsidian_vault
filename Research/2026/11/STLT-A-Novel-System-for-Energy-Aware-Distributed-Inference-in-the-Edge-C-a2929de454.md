---
title: "STLT: A Novel System for Energy-Aware Distributed Inference in the Edge-Cloud-Space Continuum"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01233"
tags: ["STLT", "分布式推理", "能量感知"]
---

# STLT: A Novel System for Energy-Aware Distributed Inference in the Edge-Cloud-Space Continuum

提出STLT两阶段系统，在LEO卫星与地面站间动态选择DNN分割点，决策延迟降25.1%、能耗降27.5%。

[阅读原文](https://arxiv.org/abs/2611.01233)

## 内容

arXiv:2611.01233v1 Announce Type: cross
Abstract: Low Earth Orbit satellites are pivotal for Earth observation tasks such as wildfire detection, capturing imagery for analysis by Deep Neural Networks (DNNs). On-board analysis reduces downlink volume, but severe energy constraints force a trade-off between computation and data transmission. Splitting the DNN between satellite and ground turns this balance into a design choice, where the split point determines combined computation and downlink energy. Existing approaches typically rely on static split-point decisions that fail to account for dynamic space conditions, or on complex algorithms, historical data, or prediction models that introduce significant overhead. To address these shortcomings, we present STLT, a two-stage system for energy-aware distributed inference between LEO satellites and a ground station. First, an offline analyzer characterizes the DNN architecture to identify a set of favorable split points, consequently reducing the search space. Second, an on-board algorithm performs lightweight energy-aware split selection, dynamically choosing from this pre-computed set based on the current state of the environment. We evaluate STLT on a real-world satellite telemetry dataset, showing that it reduces the split-candidate search space by 30.7% on average, lowers decision latency by 25.1% and energy by 27.5% on average, and delivers up to 20.1% more inference tasks than a state-of-the-art satellite-ground co-inference baseline while consuming 8.8% less energy overall.
