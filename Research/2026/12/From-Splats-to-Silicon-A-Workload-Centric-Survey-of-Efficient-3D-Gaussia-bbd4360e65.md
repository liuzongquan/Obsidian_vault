---
title: "From Splats to Silicon: A Workload-Centric Survey of Efficient 3D Gaussian Splatting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06157"
tags: ["3D高斯泼溅", "性能分析", "GSPROF"]
---

# From Splats to Silicon: A Workload-Centric Survey of Efficient 3D Gaussian Splatting

以工作负载为中心综述高效3D高斯泼溅，结合受控GPU剖析指出关联数少不等于低延迟，并开源剖析工具GSPROF。

[阅读原文](https://arxiv.org/abs/2609.06157)

## 内容

arXiv:2609.06157v2 Announce Type: replace-cross
Abstract: 3D Gaussian splatting (3DGS) represents scenes with explicit Gaussians for interactive view synthesis, yet its efficiency varies widely across scenes, viewpoints, resolutions, and platforms. Existing studies optimize algorithms, GPU runtimes, and architectural support, but isolated metrics such as model size, Gaussian counts, and local speedups rarely predict end-to-end performance. This survey unifies all three layers along a shared rendering and update path through a workload-centric framework tracing five counts from resident Gaussians through active sets, Gaussian--tile associations, and pixel evaluations to blended contributions. Pairing this synthesis with controlled GPU profiling under matched inputs and quality bounds across scenes, resolutions, trajectories, and backends reveals three concrete cross-layer findings. First, fewer associations or smaller compressed models can still increase latency or DRAM traffic when temporary attribute copying or per-frame decoding offsets geometric savings. Second, tiling granularity balances opposing stage costs, while fixed screen-space culling exposes resolution- and trajectory-dependent quality and tail-latency trade-offs. Third, faster rasterization shifts bottlenecks toward updates, memory transfers, and cross-frame recovery, while unaligned rendering defaults can silently confound comparisons. We conclude with evaluation principles and open directions, our profiling toolkit GSPROF is available at https://github.com/HAPPYPMN/gsprof
