---
title: "Same Storm, Two Satellites: Measuring Acquisition Sensitivity in Learned Tropical Cyclone Intensity Estimates"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00055"
tags: ["热带气旋", "卫星偏差", "强度估计"]
---

# Same Storm, Two Satellites: Measuring Acquisition Sensitivity in Learned Tropical Cyclone Intensity Estimates

用同一时刻双卫星重叠观测度量气旋强度估计的采集敏感性，同一模型对同一天气系统分歧约10节。

[阅读原文](https://arxiv.org/abs/2612.00055)

## 内容

arXiv:2612.00055v1 Announce Type: new
Abstract: Historical tropical cyclone intensity records span several generations of geostationary satellite, so a learned estimator applied to them crosses acquisition regimes whose effect on its predictions is hard to measure. Overlapping coverage offers a direct route: a storm is routinely imaged by two spacecraft within one nominal time slot, giving two factual observations that share a best-track label and a closely matched atmospheric state while differing in instrument and viewing geometry. On such pairs from HURSAT-B1 a standard estimator disagrees with itself by roughly 10 kt, comparable in scale to the uncertainty discussed for operational intensity estimates and invisible to the homogenised operational record, which retains one estimate per storm-time; at both sampled generation transitions it reads newer generations higher. Using these pairs to audit invariance criteria, we find that common proxies need not track the measured target: a domain-adversarial objective does not reduce the gap and increases it on the near-coincident population, and a 23% reduction in the gap leaves the domain probe no weaker. A criterion defined on the paired coupling achieves that reduction, whereas matching or marginal criteria given the identical pairs recover about a fifth of it. The pair index is available from the authors on request.
