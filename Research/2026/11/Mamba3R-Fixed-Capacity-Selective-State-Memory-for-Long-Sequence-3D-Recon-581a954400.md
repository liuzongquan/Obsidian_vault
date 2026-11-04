---
title: "Mamba3R: Fixed-Capacity Selective State Memory for Long-Sequence 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04221"
tags: ["Mamba3R", "状态记忆", "3D重建"]
---

# Mamba3R: Fixed-Capacity Selective State Memory for Long-Sequence 3D Reconstruction

提出固定容量选择性状态记忆适配器，仅训练128万参数提升长序列3D重建。

[阅读原文](https://arxiv.org/abs/2611.04221)

## 内容

arXiv:2611.04221v1 Announce Type: new
Abstract: Streaming 3D reconstruction must maintain geometric quality over long inputs within a fixed GPU budget. A pretrained recurrent model provides bounded state, but freezing its backbone also fixes its learned state-observation interactions. We introduce Mamba3R, a jointly designed state-memory adapter that provides a trainable adaptation path without updating the backbone or task heads. A selective state-space mixer jointly transforms native state features and a fixed-capacity auxiliary memory, explicit read and write paths carry information across frames, and a decomposed feedback path regulates what the added memory feeds back. Only 1.28 million adapter parameters are trained. Under a shared periodic-reset protocol, it lowers trajectory error and improves accumulated surface and depth accuracy over recurrent baselines on public indoor and outdoor datasets and robot-recorded traversals, gaining up to 40 percent on one metric. Matched comparisons support both the choice of the mixing operator and the utility of carrying the auxiliary memory across frames. Allocated memory remains unchanged and throughput moves by at most 1.4 percent from one to two thousand frames. Replaying its recorded traversals offline, the platform's RTX 4060 averages 11.7 frames per second within 5.1 GiB with the same checkpoint, a mean throughput covering the 10 Hz sensor rate.
