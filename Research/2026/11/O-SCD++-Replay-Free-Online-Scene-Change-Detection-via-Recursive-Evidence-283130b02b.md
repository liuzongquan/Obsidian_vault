---
title: "O-SCD++: Replay-Free Online Scene Change Detection via Recursive Evidence Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.24462"
tags: ["O-SCD++", "在线变化检测", "递归融合"]
---

# O-SCD++: Replay-Free Online Scene Change Detection via Recursive Evidence Fusion

提出O-SCD++无回放在线场景变化检测，用递归证据融合提升mIoU与吞吐。

[阅读原文](https://arxiv.org/abs/2610.24462)

## 内容

arXiv:2610.24462v2 Announce Type: replace
Abstract: Online scene change detection requires an autonomous agent to detect what has changed in a previously mapped environment while it is still on site, observing from unconstrained viewpoints and without access to future observations. This causal setting is strictly harder than offline detection, and online methods have long trailed offline accuracy. Our earlier method, O-SCD, closed that gap at over 10 frames per second, but its multi-view fusion is an iterative optimization that refits a change field over a 3D Gaussian splatting map of the reference scene to all past observations at every frame. This step consumes over half of the per-frame budget and forces accuracy to be traded against speed. We present O-SCD++, a replay-free formulation that eliminates this trade-off. Because the reference map stays fixed, rendering the change field is a linear operation. Each new observation can therefore be carried onto the map's Gaussians by a single backward pass of the renderer and fused by a two-scalar recursion per Gaussian. Past observations are never stored or revisited. O-SCD++ also makes the change/no-change decision without labels or iterative optimization. It sets each frame's threshold to the exact minimizer of O-SCD's self-supervised objective over threshold masks, using one sort, and the distance to this threshold gives a per-pixel decision margin that predicts errors. On PASLCD, O-SCD++ improves change detection accuracy (mIoU) from $0.489$ to $0.575$ and throughput from $11.8$ to $25.6$ frames per second, exceeding O-SCD's offline result while remaining causal.
