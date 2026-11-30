---
title: "Localization Is Sufficient for GPS-Denied Aerial Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37888"
tags: ["GPS拒止导航", "视觉定位", "POMDP"]
---

# Localization Is Sufficient for GPS-Denied Aerial Navigation

研究无GPS无人机仅凭序列观测与参考图导航，证明定位是瓶颈，粒子滤波方法在轻度与剧烈地图变化下达0.91/0.60。

[阅读原文](https://arxiv.org/abs/2611.37888)

## 内容

arXiv:2611.37888v1 Announce Type: cross
Abstract: Zero-shot visual place recognition against georeferenced aerial imagery supports accurate GPS-denied UAV position estimation without task-specific training, but existing results rely on prescribed flight paths, inertial odometry, and maps that describe the current scene. We study what happen when the loop is closed: a UAV released at an unknown position must reach a known goal using only sequential observations and a pre-acquired reference map, with no route, no inertial odometry in the localization chain, and no training. We formalize this setting as a continuous POMDP and prove a finite-sample bound showing that the belief concentrates at a rate given by the difference between two divergences, terrain distinctiveness and reference-map staleness, and that the controller enters this rate only by choosing where the margin is sampled. A matching lower bound follows: where the margin is near-uniform over the reachable region, an information-seeking detour can improve concentration by at most a map-determined factor, and where staleness dominates it cannot help at all. Between these lies a regime of sharply varying margin in which a detour can pay, and which our benchmarks do not isolate. Empirically, we find that localization is the binding constraint: a particle filter weighted by off-the-shelf foundation-model descriptors and guided by direct goal-pointing reaches success rates of 0.91 and 0.60 across mild and severe mapchange benchmarks (temporally extended SwissView and post-disaster xBD), outperforming the strongest reinforcement learning baseline (0.76 and 0.36) and a SLAM+A pipeline (0.51 and 0.08). The advantage widens as the map ages: SLAM+A falls from 0.51 to 0.08 under structural change, the belief-space approach from 0.91 to 0.60. As the analysis predicts, four active-localization mechanisms give no improvement on these two benchmarks and often cost efficiency.
