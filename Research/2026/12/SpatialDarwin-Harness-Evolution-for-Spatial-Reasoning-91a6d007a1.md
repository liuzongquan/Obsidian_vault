---
title: "SpatialDarwin: Harness Evolution for Spatial Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04338"
tags: ["Darwin", "空间推理", "harness进化"]
---

# SpatialDarwin: Harness Evolution for Spatial Reasoning

让VLM编码代理进化空间推理harness，以更少token接近专家设计性能并零样本迁移。

[阅读原文](https://arxiv.org/abs/2612.04338)

## 内容

arXiv:2612.04338v1 Announce Type: cross
Abstract: Spatial reasoning remains challenging for frontier vision-language models (VLMs). Recent hand-designed harnesses substantially improve spatial reasoning, suggesting that much of the gap is procedural, not perceptual: the model often sees the right evidence but combines it wrongly. We study whether autonomous harness evolution, which has improved other reasoning-heavy tasks, can close this gap, and what it discovers when it does. In SpatialDarwin, a VLM coding agent evolves the spatial reasoning harness around a frozen policy under three conditions: prompt-alone, prompt-and-tools, and prompt + tools + code. Evolution improves held-out performance in every condition. Across independent runs, the harnesses converge on well-known multi-view procedures and evolved tools echo classical vision, including SIFT matching and optical flow. Starting from a minimal seed harness, our evolved harnesses approach the strongest expert-designed harness on MMSI-Bench (69.3% mean over three runs vs 70.6%) while using more than 12x fewer inference tokens per question. Because it reflects the structure of the problem rather than quirks of a benchmark or model, it transfers zero-shot to five unseen benchmarks and five unseen policies. Project page: [https://spatialdarwin.github.io](https://spatialdarwin.github.io)
