---
title: "AlignPre: Skill-Aligned Post-Training for Latent-Free Generative Precipitation Nowcasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34101"
tags: ["AlignPre", "降水临近预报", "流匹配"]
---

# AlignPre: Skill-Aligned Post-Training for Latent-Free Generative Precipitation Nowcasting

论文提出AlignPre，用技能对齐后训练把预报检验指标转为可微目标，提升多个降水临近预报基准。

[阅读原文](https://arxiv.org/abs/2611.34101)

## 内容

arXiv:2611.34101v1 Announce Type: cross
Abstract: Precipitation nowcasting requires accurate short-term predictions under rapidly evolving spatiotemporal dynamics. Generative diffusion models can produce detailed and competitive radar forecasts by modeling conditional distributions. However, most existing approaches rely on separately trained components, such as deterministic branches or latent compression modules. More fundamentally, distribution matching alone fails to explicitly optimize operational forecast skill. We propose AlignPre, a streamlined pixel-space nowcasting framework that bridges this gap via skill-aligned post-training (SAPT). AlignPre employs an end-to-end flow-matching forecaster with a hierarchical spatiotemporal architecture for distribution matching and direct radar-field synthesis, without latent compression. During post-training, SAPT exploits the analytic structure of forecast verification scores to construct a differentiable objective. By backpropagating gradients of this objective from radar fields to the generator, SAPT turns forecast verification into direct training feedback. Across three real-world benchmarks spanning different forecast horizons, AlignPre consistently surpasses state-of-the-art deterministic and generative baselines in forecast skill, demonstrating that aligning generative modeling with domain-specific verification provides an effective paradigm for meteorological forecasting.
