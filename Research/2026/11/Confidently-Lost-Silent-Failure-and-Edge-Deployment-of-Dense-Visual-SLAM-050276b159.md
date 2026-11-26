---
title: "Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30173"
tags: ["MASt3R-SLAM", "低光SLAM", "静默失效"]
---

# Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation

研究稠密视觉SLAM在极低光下的静默失效机制，并在边缘设备复现。

[阅读原文](https://arxiv.org/abs/2611.30173)

## 内容

arXiv:2611.30173v1 Announce Type: cross
Abstract: Dense visual SLAM built on learned two-view geometry is evaluated in good light; in low light it fails silently. Two frames of 9-level quantized noise, no scene at all, give MASt3R-SLAM's network a cross-view geometric self-consistency of 0.936; a real dark frame pair gives 0.935. Starved of structure, the network invents the same geometry for both views and the system trusts the agreement: on a dark sequence it consumes 1,605 frames, emits 7 keyframes, rejects no factor-graph edges and reports full frame rate, while over 95% of the correspondences it accepts violate the ground-truth epipolar geometry. One inflated statistic is read by two subsystems against thresholds in opposite directions, so keyframing starves while relocalization accepts almost every candidate. The same statistic, read at keyframe-pair baselines, separates the confident collapse from working runs on the ETH3D dark sequences without ground truth or extra computation (in-sample). Low-light-adapted weights take tracked trajectories from 1/6 to 5/6, as does retuning two thresholds; neither yields accurate ones, because the adaptation withdraws confidence from wrong geometry rather than finding right geometry. Replayed on a Jetson AGX Orin carried by a legged robot, the mechanism's signature reproduces on the two darkest of four routes, and which of its faces appears varies with route geometry and sensor encoding. The network does not lose confidence in the dark; it manufactures it.
