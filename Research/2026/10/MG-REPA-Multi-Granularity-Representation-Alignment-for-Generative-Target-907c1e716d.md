---
title: "MG-REPA: Multi-Granularity Representation Alignment for Generative Target Speaker Extraction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32161"
tags: ["MG-REPA", "目标说话人提取", "表征对齐"]
---

# MG-REPA: Multi-Granularity Representation Alignment for Generative Target Speaker Extraction

提出帧级与语句级多粒度表征对齐，Libri2Mix上以3.0倍与2.1倍更少epoch达到基线指标。

[阅读原文](https://arxiv.org/abs/2610.32161)

## 内容

arXiv:2610.32161v1 Announce Type: cross
Abstract: Generative target speaker extraction (TSE) models achieve high-quality extraction, but suffer from considerably slow training convergence. Representation Alignment (REPA) accelerates diffusion transformer training by aligning hidden states with a pre-trained Self-Supervised Learning (SSL) teacher. However, existing alignment in the speech and audio domain operates at a single granularity. For TSE, frame-level alignment leaves the global, time-invariant characteristics of the target speech implicit, whereas utterance-level alignment leaves the time-varying content implicit, even though extracting the target requires both. We propose Multi-Granularity Representation Alignment (MG-REPA), aligning the hidden states with an SSL model at the frame level and a speaker verification model at the utterance level. We further apply temporal normalization to the frame-level target, removing its utterance-level statistics so that each branch concentrates on its granularity. On Libri2Mix, MG-REPA reaches the OVRL and PESQ of a MeanFlow-TSE baseline with $3.0\times$ and $2.1\times$ fewer epochs, respectively. Trained for 750 epochs, it is competitive with the published 2,000-epoch baseline on intrusive metrics while improving non-intrusive metrics. An ablation demonstrates that MG-REPA outperforms alignment at a single granularity.
