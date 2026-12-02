---
title: "Metric Depth Extrapolation Beyond Sensing Range via Boundary-Referenced Geometric Transport"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00730"
tags: ["深度外推", "边界参考", "主动传感"]
---

# Metric Depth Extrapolation Beyond Sensing Range via Boundary-Referenced Geometric Transport

把超出传感量程的深度恢复写为边界参考坐标下的几何传输，5米截止下越界AbsRel 0.062，较最佳基线降47.2%。

[阅读原文](https://arxiv.org/abs/2612.00730)

## 内容

arXiv:2612.00730v1 Announce Type: new
Abstract: Mobile active depth sensors return no measurements beyond a maximum range of about 5 m. Unlike sparse depth completion, where observations are spread over the scene, range truncation confines all measurements to the near field and leaves contiguous far-field surfaces unobserved, constrained only by $z \geq R$. On this task, eight of nine representative completion and prior-alignment baselines systematically underestimate far-field depth. We formulate range-limited depth recovery in boundary-referenced coordinates whose origin is the sensing cutoff for both metric depth and monocular structure. Global scale is calibrated without regressing near-field depth: the share of sensor cells that return a measurement fixes the quantile of monocular structure that sits at the boundary. A spatially aligned transformer then transports near-field ratios and planes beyond the range in inverse depth. Because coordinates and operators are invariant to joint scaling of scene and range, the model is trained on small rooms only. On seven multi-room buildings at a 5 m cutoff and four sensor resolutions, it reaches 0.062 out-of-range AbsRel at 640x480, 47.2% below the strongest baseline (0.118), with a pooled signed relative error of +0.011, and is the most accurate method at every resolution.
