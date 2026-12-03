---
title: "Object persistence under correlated RGB-D misses: a matched-count study of evidence accumulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04232"
tags: ["RGB-D", "目标持久性", "证据累积"]
---

# Object persistence under correlated RGB-D misses: a matched-count study of evidence accumulation

研究RGB-D连续漏检下目标存在信念的更新方式，指出相关漏检不应视为独立证据。

[阅读原文](https://arxiv.org/abs/2612.04232)

## 内容

arXiv:2612.04232v1 Announce Type: new
Abstract: A robot revisiting a scene must decide whether a previously observed object remains at its remembered location or was simply missed by perception. Consecutive RGB-D misses can share viewpoint, occlusion, and frontend failure modes, so treating them as independent may overstate evidence for departure. We study how repeated misses should update remembered-object belief. Under a common observation and localization model, we compare IID accumulation, redundancy-aware thinning, adaptive detection probability, and two-state Markov reliability. A matched-count stress test fixes scene evolution, route, and miss count while placing 30% of eligible misses either across dispersed frames or in one contiguous run. Because missed frames are not opportunity-matched, the test measures cluster sensitivity rather than a pure order effect. IID has the lowest dispersed-miss NLL (0.841) but incurs a 3.073 cluster penalty. Thinning reduces this penalty to 1.020, while adaptive and Markov models are less cluster-sensitive but fit dispersed misses worse. With the fixed RGB-D frontend and moderate pose error, adaptive detection probability has the lowest observed NLL (1.636), with no resolved Markov improvement. These results show that correlated misses should not automatically count as fresh independent evidence.
