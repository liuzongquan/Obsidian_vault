---
title: "RevealBelief: Calibrated Spatial Reasoning from Revealing Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40517"
tags: ["RevealBelief", "校准空间推理", "Brier降6.8%"]
---

# RevealBelief: Calibrated Spatial Reasoning from Revealing Views

提出RevealBelief，蒸馏揭示视角教师为问题无关场景分布，校准部分观测下的空间推理。

[阅读原文](https://arxiv.org/abs/2611.40517)

## 内容

arXiv:2611.40517v1 Announce Type: new
Abstract: Spatial reasoning from a few images requires probabilities for relations that the images do not resolve. Imagined viewpoints help inspect a proposed scene, while an acquired viewpoint provides evidence about which scene is present. We study calibrated spatial reasoning under partial observation: a system must answer related questions from one belief and revise those answers when new evidence arrives. We propose RevealBelief, which distills a teacher with additional revealing views into a question-independent scene distribution. A joint answer loss couples related events. Shared scene samples support geometric queries and a compact rendered-language readout. On ScanNet, RevealBelief lowers Brier score by 6.8% and selective risk by 16.8% against scene-likelihood training; its Brier advantage increases to 13.9% after one acquired view. Across five held-out query families it improves accuracy over answer distillation by 4.6 points. End-to-end language evaluation, doubled-update controls, and exact-posterior diagnostics connect these gains to belief learning, scene reuse, and conditional visual computation.
