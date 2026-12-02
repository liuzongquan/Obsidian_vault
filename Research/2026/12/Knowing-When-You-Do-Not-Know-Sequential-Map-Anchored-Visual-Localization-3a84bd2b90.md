---
title: "Knowing When You Do Not Know: Sequential Map-Anchored Visual Localization for GNSS-Denied UAV Flight"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00042"
tags: ["视觉定位", "GNSS拒止", "粒子滤波"]
---

# Knowing When You Do Not Know: Sequential Map-Anchored Visual Localization for GNSS-Denied UAV Flight

融合跨视角匹配与视觉里程计，十条真实无人机飞行中位误差8.4-24.8米，并可用匹配率预判可用性。

[阅读原文](https://arxiv.org/abs/2612.00042)

## 内容

arXiv:2612.00042v1 Announce Type: new
Abstract: Matching a downward-looking camera against a pre-loaded satellite map is the standard route to absolute position when GNSS is denied. The recent literature optimises this as a single-image retrieval problem, and the common benchmark is close to saturated. A flying aircraft, however, produces a sequence, and in that setting the larger problem is that many frames cannot be matched at all. We fuse cross-view matching with visual odometry in a particle filter and evaluate on ten real UAV survey flights spanning 406-2572 m altitude, 9-103 km per flight and acquisition dates from 2016 to 2023. On the seven flights whose imagery is usable against the basemap the system holds a median error of 8.4-24.8 m with at least 99.7% of frames localised, while visual odometry alone drifts 2803 m over 74 km. The same machinery gives two further results. The residual rotation of each map match exposes the platform's heading error, so the system can calibrate its own magnetometer deviation without GNSS, cutting odometry drift from 3.795% to 0.865% of distance travelled. The match rate, which can be measured on a planned route before flight, predicts whether the system will work there at all ($\rho=-0.764$ against log error, with a threshold near 50%). We also report a negative result. Replacing LoFTR with RoMa raises the match rate on the failing flights from 12-42% to 96-100%, yet makes end-to-end accuracy much worse, because RoMa returns confident correspondences for unrelated imagery. In localization, a matcher earns its place by returning nothing when the imagery does not match.
