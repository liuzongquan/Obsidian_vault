---
title: "Go Far, Look Less: Active Multi-Room Reconstruction with Persistent Goals and Selective Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30802"
tags: ["ROAM-GS", "多房间重建", "主动视图"]
---

# Go Far, Look Less: Active Multi-Room Reconstruction with Persistent Goals and Selective Views

提出ROAM-GS训练无关主动多房间重建，用持久目标与选择性视角，在HSSD/HM3D大幅提升覆盖率。

[阅读原文](https://arxiv.org/abs/2611.30802)

## 内容

arXiv:2611.30802v1 Announce Type: new
Abstract: Active 3D reconstruction aims to allocate a sparse view budget to recover complete geometry and high-fidelity renderings. However, existing methods degrade sharply in multi-room homes: myopic next-best-view scoring gives transit no credit for distant rooms and over-polishes irreducible nearby residuals, whereas dense mappers reach far rooms only by streaming thousands of frames. We propose ROAM-GS, a training-free active multi-room reconstruction framework that couples persistent goals with selective views: each decision selects a goal and a variable-horizon prefix toward it, capturing only at its endpoint. A Surface Reconstruction Memory scores poses by projecting post-update defects and viewing directions. Persistent goals credit transit with their remaining value and are released once arrivals stop measurably improving them. Without per-scene tuning, ROAM-GS achieves state-of-the-art multi-room reconstruction while preserving single-room Replica fidelity, raising mean coverage from 74% to 93% on HSSD and from 47% to 96% (+11.7 dB PSNR) on HM3D, and matching 90-minute dense mapping using $173\times$ fewer views.
