---
title: "FoveaFocus: Foveated Width-and-Depth Visual Test-Time Scaling for GUI Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05094"
tags: ["FoveaFocus", "GUI定位", "ScreenSpot-Pro"]
---

# FoveaFocus: Foveated Width-and-Depth Visual Test-Time Scaling for GUI Grounding

提出免训练视觉测试时扩展框架FoveaFocus，在ScreenSpot-Pro上最高提升18.47点，达76.79%。

[阅读原文](https://arxiv.org/abs/2612.05094)

## 内容

arXiv:2612.05094v1 Announce Type: cross
Abstract: GUI grounding translates natural-language instructions into precise screen coordinates for visual GUI agents. On high-resolution professional interfaces, however, single-pass predictions suffer from region-level ambiguity and fine-grained click imprecision, whereas naive local crop-and-zoom often cuts off distant labels or headers needed to disambiguate candidates. We propose FoveaFocus, a training-free visual test-time scaling framework that unifies parallel width exploration and adaptive depth refinement via coordinate-driven foveated resampling. Using only predicted coordinates from a frozen model, FoveaFocus explores search width by clustering sampled full-screen clicks into candidate regions, bridges global and local views via a per-cluster density warp that magnifies nearby rows and columns while preserving full-screen context, and regulates refinement depth via local verification and a consistency gate. Across four frozen open-weight (7B-32B) and proprietary API backbones, FoveaFocus consistently improves grounding without fine-tuning, boosting accuracy by up to 18.47 points on ScreenSpot-Pro (reaching 76.79% on Qwen3-VL-32B-Instruct and 72.55% on non-reasoning GPT-6 Luna) and up to 7.06 points on OSWorld-G (reaching 84.51% and 87.65%). Code is available at https://github.com/idd-d/FoveaFocus
