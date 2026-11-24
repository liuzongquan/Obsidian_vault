---
title: "Analyzing and Improving FlowMap Distillation of Autoregressive Video Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31164"
tags: ["FlowMap蒸馏", "自回归视频", "少步生成"]
---

# Analyzing and Improving FlowMap Distillation of Autoregressive Video Models

分析自回归视频FlowMap蒸馏，加入抗漂移与运动感知引导，4步π-Flow学生匹配14B DMD质量。

[阅读原文](https://arxiv.org/abs/2611.31164)

## 内容

arXiv:2611.31164v1 Announce Type: new
Abstract: FlowMap distillation offers a natural route to few-step generative modeling by directly learning a teacher's denoising trajectories. Yet for autoregressive (AR) video generation, existing few-step models still rely on distribution matching distillation (DMD) to remain competitive, sacrificing sample diversity and requiring a large bidirectional teacher. In this work, we analyze what limits standalone AR FlowMap distillation and introduce two complementary guidance mechanisms to close this gap: (1) anti-drifting guidance, which helps the AR teacher correct drifted student rollouts by training an auxiliary model to mimic student drift and using it as a negative guidance branch; and (2) motion-aware guidance, which makes motion easier for a FlowMap student to learn by locating motion patches and selectively applying skip-layer guidance. Empirically, our approach applies to $\pi$-Flow, MeanFlow, and consistency distillation with 1.3B AR teachers, improving generation quality and reducing drift over 30 s rollouts. Notably, our 4-step $\pi$-Flow students match DMD students distilled from 14B teachers on VBench while preserving the sample diversity of their AR teachers, demonstrating that pure FlowMap distillation is effective for few-step autoregressive video generation.
