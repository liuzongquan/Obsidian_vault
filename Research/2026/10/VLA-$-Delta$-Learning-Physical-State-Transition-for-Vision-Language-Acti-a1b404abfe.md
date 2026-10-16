---
title: "VLA-$\\Delta$: Learning Physical State Transition for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21306"
tags: ["VLA-Δ", "物理状态转移", "机器人控制"]
---

# VLA-$\Delta$: Learning Physical State Transition for Vision-Language-Action Models

论文提出VLA-Δ框架，以物理状态转移为监督，在LIBERO、RoboTwin和真机实验中取得竞争性表现。

[阅读原文](https://arxiv.org/abs/2610.21306)

## 内容

arXiv:2610.21306v1 Announce Type: new
Abstract: Vision-language-action (VLA) models transfer semantic knowledge acquired through vision-language pretraining to robot control, achieving strong performance across various benchmarks. However, most VLAs directly map observations to demonstrated actions without explicit supervision of intermediate physical state changes, making them prone to overfitting observation-action correspondences. Some methods introduce intermediate reasoning or future-state prediction in language, visual, or latent spaces to guide action generation, but do not explicitly supervise the physical state transition itself. We therefore propose VLA-$\Delta$, a general framework that uses physical changes between current and future states as explicit learning targets. To support this objective, we construct a large-scale pretraining dataset and derive physical state-transition annotations covering task-relevant semantics and visual motion changes, providing more direct supervision for continuous action generation. During inference, the model generates actions directly from current observations without additional inference overhead. VLA-$\Delta$ achieves performance competitive with the state of the art on LIBERO and RoboTwin, and outperforms $\pi\_{0.5}$ in real-robot experiments. Our code is available at https://github.com/ZJU-OmniAI/VLA-Delta
