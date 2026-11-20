---
title: "Tracking Objects Through Assembly and Decomposition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26269"
tags: ["Atlas", "装配跟踪", "OmniST基准"]
---

# Tracking Objects Through Assembly and Decomposition

提出零样本系统Atlas，通过正向与反向时空划分同时检测物体分解与装配事件，并发布OmniST基准。

[阅读原文](https://arxiv.org/abs/2611.26269)

## 内容

arXiv:2611.26269v1 Announce Type: new
Abstract: Tracking objects through transformations is essential for understanding real-world dynamics. Recent work has extended traditional object tracking to detect state changes. However, existing methods require an initial object prompt and detect only its decompositions, missing assembly events, which begin with multiple objects rather than one. We therefore introduce a prompt-free formulation of this task, where the goal is to recover all object tracks and detect both decomposition and assembly events given only a video. Our key insight is that assembly is decomposition in reverse. Building on this insight, we present Atlas, a zero-shot system that constructs and jointly reasons over forward and reverse spatiotemporal partitions to recover object tracks and their transformations. We further introduce OmniST, a benchmark with dense annotations of objects and both transformation types. On OmniST, Atlas recovers more than twice as many state changes as prior methods while remaining competitive on existing benchmarks that only evaluate decomposition.
