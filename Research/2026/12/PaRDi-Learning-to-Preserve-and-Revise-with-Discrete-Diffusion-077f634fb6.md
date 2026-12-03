---
title: "PaRDi: Learning to Preserve and Revise with Discrete Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03638"
tags: ["PaRDi", "离散扩散", "图像编辑"]
---

# PaRDi: Learning to Preserve and Revise with Discrete Diffusion

提出PaRDi离散扩散框架，在同一条生成轨迹中保留源内容并迭代修订。

[阅读原文](https://arxiv.org/abs/2612.03638)

## 内容

arXiv:2612.03638v1 Announce Type: cross
Abstract: Existing discrete diffusion methods for image editing often encode the source as a reference sequence and generate a separate target from a fully masked canvas---a paradigm we call reference-based regeneration. This forces even content meant to remain unchanged to be generated again, potentially introducing unwanted drift, such as background changes during foreground edits or facial changes during clothing edits. We introduce PaRDi, a discrete diffusion framework that starts from the source canvas and models preservation and repeated revision within the same dynamics. Each token can retain its value or pass through MASK before taking a new value, and newly generated tokens remain eligible for further revision. These asynchronous updates produce partially revised canvases in which preserved source tokens and completed revisions jointly guide subsequent generation, supporting both local and image-wide edits. Endpoint-conditioned bridges, combined with constant paths at unchanged positions, analytically provide training-state distributions and transition targets, yielding training canvases and transition-matching objectives without hand-designed remasking trajectories.
