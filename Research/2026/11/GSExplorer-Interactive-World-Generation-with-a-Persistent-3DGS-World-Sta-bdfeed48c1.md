---
title: "GSExplorer: Interactive World Generation with a Persistent 3DGS World State"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01543"
tags: ["GSExplorer", "3DGS", "世界生成"]
---

# GSExplorer: Interactive World Generation with a Persistent 3DGS World State

GSExplorer用持久3DGS世界状态做生成-重建闭环，单步外推相机控制得分99.07，长序列回访一致性强。

[阅读原文](https://arxiv.org/abs/2611.01543)

## 内容

arXiv:2611.01543v2 Announce Type: replace-cross
Abstract: Interactive world generation requires both accurate local control and stable scene consistency over long rollouts. Existing methods improve local generation through camera or geometry conditioning and extend historical context with memory mechanisms. However, long-horizon exploration remains challenging due to incomplete target-view guidance and inconsistencies accumulated during scene updates. We present \textbf{GSExplorer}, a generation--reconstruction framework built around a persistent 3D Gaussian world state. At each step, the current 3DGS scene provides multimodal rendering conditions for a video generator, while camera geometry is injected through a separate Relative Ray Encoding branch. Generated videos are then fed back to a SLAM-based reconstruction backend, where appearance and geometric consistency checks produce a shared support mask for selective scene updates and cross-chunk pose refinement. We further design a data-construction pipeline that reproduces realistic 3DGS degradation during scene extrapolation, yielding 293K training pairs of degraded multimodal renderings and real target videos. GSExplorer achieves the best overall performance among the compared methods on both single-step and three-step WorldScore evaluation, including a Camera Control score of 99.07 in single-step extrapolation. On 481-frame leave-and-return rollouts, it also shows strong revisit consistency.
