---
title: "LoRATv3: Foveated Search and Low-Cost Relocation in Frame-Wise Causal Trackers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00520"
tags: ["LoRATv3", "视觉跟踪", "注视式搜索"]
---

# LoRATv3: Foveated Search and Low-Cost Relocation in Frame-Wise Causal Trackers

LoRATv3引入中心密集周边稀疏的注视式搜索区与存在性头触发重定位，VastTrack上SUC提升3点且保持591fps。

[阅读原文](https://arxiv.org/abs/2612.00520)

## 内容

arXiv:2612.00520v1 Announce Type: new
Abstract: In real-world applications, visual trackers often struggle under fast motion, full occlusion, and out-of-view, when the target lies outside their local search region. In this paper, we introduce LoRATv3, a one-stream tracker built on LoRATv2 that addresses this limitation with two designs. First, we propose a foveated search region, which samples its center densely and its periphery progressively more sparsely. With the same number of tokens and the same sampling density at the center, it covers four times the area of a uniform search region, allowing LoRATv3 to track fast-moving targets. As this design encodes the positional prior in the input, LoRATv3 removes the Hanning window penalty. Second, we introduce a presence head, which decouples the prediction of target presence from localization, making its presence score a reliable signal for relocation. A low presence score triggers relocation on a second foveated search region around the last confident bounding box at a low additional cost. LoRATv3-B224 improves the SUC of LoRATv2-B224 from 72.0% to 74.7% on LaSOT and from 39.1% to 42.1% on VastTrack, running at 591 fps with 25.2G MACs. LoRATv3-L378 improves the SUC of LoRATv2-L378 from 76.1% to 76.9% on LaSOT and from 44.2% to 48.7% on VastTrack, running at 215 fps with 279.4G MACs. With relocation, LoRATv3-B224+ and LoRATv3-L378+ achieve 76.1% and 78.1% on LaSOT. The code is available at https://github.com/LitingLin/LoRATv3.
