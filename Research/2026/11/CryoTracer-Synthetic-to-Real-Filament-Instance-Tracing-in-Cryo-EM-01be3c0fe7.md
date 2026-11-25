---
title: "CryoTracer: Synthetic-to-Real Filament Instance Tracing in Cryo-EM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.18696"
tags: ["CryoTracer", "冷冻电镜", "中心线追踪"]
---

# CryoTracer: Synthetic-to-Real Filament Instance Tracing in Cryo-EM

提出合成到真实的CryoTracer框架，以有序中心线折线预测丝状体实例，在EMPIAR-10022上完整丝mF1最高。

[阅读原文](https://arxiv.org/abs/2610.18696)

## 内容

arXiv:2610.18696v2 Announce Type: replace
Abstract: Filament picking in cryo-electron microscopy requires tracing continuous centerlines while preserving filament identity through crossings and low-contrast regions. Established pickers such as Topaz and crYOLO construct traces by linking local predictions, which can fragment filaments or connect them incorrectly. Preserving filament identity helps keep segments associated for the analysis of polymorphic specimens. However, expert centerline annotations for training are scarce and costly to obtain. We introduce CryoTracer, a synthetic-to-real framework that predicts individual filaments as ordered centerline polylines. Its transformer decoder jointly refines filament predictions using image features sampled around each curve. A discrete Fr\'echet objective guides instance matching and curve regression while treating both tracing directions as equivalent. Procedural micrographs vary filament geometry, crossings, and image appearance, providing exact centerline labels for pretraining. We then fine-tune the model on annotated real micrographs. We compare CryoTracer with five reference methods on EMPIAR-10022 and a private, in-house $\alpha$-synuclein collection. The standard regime uses the full training partition, while the practical regime limits training to 50 annotated micrographs. A separate $\alpha$-synuclein split tests transfer to held-out sessions. CryoTracer achieves the highest complete-filament mF1, continuous coverage, and crossing accuracy among the evaluated methods in both regimes. We release new filament centerline annotations for EMPIAR-10022. Code and data are available at https://github.com/cryotracer/cryotracer
