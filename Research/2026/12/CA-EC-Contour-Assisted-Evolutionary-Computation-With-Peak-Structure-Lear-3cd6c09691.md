---
title: "CA-EC: Contour-Assisted Evolutionary Computation With Peak Structure Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15641"
tags: ["进化计算", "峰结构学习", "等高线"]
---

# CA-EC: Contour-Assisted Evolutionary Computation With Peak Structure Learning

提出轮廓辅助进化计算CA-EC，由等高线估计峰的位置高度与形状以引导搜索，二维基准评估次数明显减少。

[阅读原文](https://arxiv.org/abs/2611.15641)

## 内容

arXiv:2611.15641v2 Announce Type: replace-cross
Abstract: The solutions evaluated during the run of an evolutionary algorithm (EA) carry information about the peak structure of the fitness landscape. This paper proposes contour-assisted evolutionary computation (CA-EC), which estimates the locations, heights and shapes of the peaks from the contours (level sets) of a surface interpolating the evaluated solutions and directs the search to unexplored peaks. Peaks are identified by a persistence-filtered merge tree of superlevel sets in two dimensions and by hill climbing with ray-cast level sets in higher dimensions. Around a smooth peak in $d$ dimensions, the volume of the superlevel set raised to the power $2/d$ vanishes linearly at the peak height and its centroid approaches the peak location linearly; fitting these laws to nested level sets extrapolates peak height and location, and second moments give the shape. CA-EA inserts contour steps into a genetic algorithm, differential evolution or particle swarm optimization, each starting local search from the extrapolated location of a peak selected by extrapolated height. CA-SAEA, for expensive optimization, enters each peak at the surface maximum and samples it with the estimated shape within its own trust radius; since maps built from few solutions rank peaks unreliably, it maintains several candidate peaks and progressively reduces them to one. On two-dimensional benchmarks, CA-EA requires substantially fewer evaluations than the underlying EAs; with $50d$ evaluations, CA-SAEA reaches lower errors than DYCORS and TS-DDEO on most functions in five to twenty dimensions, and than DYCORS in thirty.
