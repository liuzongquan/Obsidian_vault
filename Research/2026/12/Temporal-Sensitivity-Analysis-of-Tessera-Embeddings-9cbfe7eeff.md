---
title: "Temporal Sensitivity Analysis of Tessera Embeddings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.27175"
tags: ["Tessera", "时间敏感性", "土地覆盖"]
---

# Temporal Sensitivity Analysis of Tessera Embeddings

冻结Tessera编码器并改变观测窗口，评估土地覆盖制图性能，发现嵌入价值任务相关，时间覆盖是可调成本而非固定前提。

[阅读原文](https://arxiv.org/abs/2608.27175)

## 内容

arXiv:2608.27175v2 Announce Type: replace
Abstract: Many Earth Observation applications need land-use/land-cover maps that are both precise and frequently updated, yet the strongest Earth Observation foundation models build their embeddings from a full year of observations. We present a controlled study of the temporal sensitivity of Tessera, one of these leading foundation models, for land-use/land-cover mapping. Keeping the encoder frozen, we recompute its embeddings over varying observation windows, from a full year down to a single day. We use them as inputs to a linear probe and a UNet segmentation head, benchmarking both of them against from-scratch networks on LUCAS, DynamicEarthNet, and PASTIS-R datasets. We show that the value of the embeddings is task-dependent. Where classes are separated by phenology, as for the crop types of PASTIS-R, they reach a mean Intersection-over-Union of $58.3$, $13\%$ above a temporal network trained from scratch (U-TAE) and $46\%$ above composite-based UNets. Where classes are temporally stable (e.g., forests in DynamicEarthNet and LUCAS), embedding-based and from-scratch models match only under full supervision. On both datasets, Tessera embeddings remain markedly more label-efficient. Degradation under shorter temporal windows is gradual and class-dependent. Contracting the window from one year to one month costs $39\%$ of the segmentation accuracy on PASTIS-R but only $5\%$ on DynamicEarthNet. Single-day embeddings still classify land cover in LUCAS with a balanced accuracy $2.9$ times the chance level. Our study shows that temporal coverage is therefore a tunable cost rather than a fixed prerequisite, opening regimes such as low-latency mapping and faster land-use/land-cover refresh cycles.
