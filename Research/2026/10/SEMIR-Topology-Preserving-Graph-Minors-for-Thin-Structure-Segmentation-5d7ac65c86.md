---
title: "SEMIR: Topology-Preserving Graph Minors for Thin-Structure Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.24935"
tags: ["SEMIR", "图子式", "细结构分割"]
---

# SEMIR: Topology-Preserving Graph Minors for Thin-Structure Segmentation

提出SEMIR，用参数化图子式替代像素格，保持细结构连通性，在输电线/裂缝/车道分割上匹配或超越基线。

[阅读原文](https://arxiv.org/abs/2606.24935)

## 内容

arXiv:2606.24935v2 Announce Type: replace
Abstract: Thin-structure segmentation--power lines, cracks, lane markings at 1-3 pixel width--requires preserving connectivity that standard representations preclude: patching severs continuous structures and conventional superpixels merge thin targets into background before classification. Topology-aware losses penalize connectivity breaks at the objective level but cannot recover what the representation has already destroyed. We propose SEMIR, a framework that replaces the pixel lattice with a parameterized graph minor whose contraction map preserves thin-structure connectivity under the contraction criterion. The minor collapses millions of pixels into tens or hundreds of boundary-aligned supernodes, enabling full-resolution inference without patching at scales demonstrated up to 21 MP in this paper; a lightweight GNN classifies the reduced graph and an exact map lifts predictions to pixel resolution. One pipeline--identical architecture, features, loss, and GNN hyperparameters across all dataset--matches or exceeds domain-specific baselines on TTPLA (power lines), CrackSeg9k (pavement cracks), and SkyScapes Lane (aerial markings) on Dice, IoU, and Boundary F1 while reducing mask fragmentation by at least 4.6x relative to SLIC at matched inference.
