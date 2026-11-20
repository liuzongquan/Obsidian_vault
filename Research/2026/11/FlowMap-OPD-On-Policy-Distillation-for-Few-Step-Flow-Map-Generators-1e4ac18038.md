---
title: "FlowMap-OPD: On-Policy Distillation for Few-Step Flow-Map Generators"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37851"
tags: ["FlowMap-OPD", "在线蒸馏", "少步生成"]
---

# FlowMap-OPD: On-Policy Distillation for Few-Step Flow-Map Generators

系统研究少步流映射生成器的在线蒸馏，发现用流映射采样、监督瞬时速度最优，300步内可整合三个专家教师。

[阅读原文](https://arxiv.org/abs/2609.37851)

## 内容

arXiv:2609.37851v2 Announce Type: replace
Abstract: Few-step flow-map generators, such as MeanFlow and consistency models, sample in a few long-range jumps. On-policy distillation (OPD) trains a student on states drawn from its own sampler, but existing methods compare teacher and student through the local stochastic transitions of a multi-step sampler, which a flow-map student never deploys. We present FlowMap-OPD, the first systematic study of OPD for flow-map students. It separates state collection from supervision: the student collects states with its native few-step sampler, while the teacher supervises the flow map, velocities induced from it, or the instantaneous velocity linked to the map by a separately weighted consistency penalty. We find that instantaneous-velocity supervision with a small consistency weight, our chosen form, transfers the teacher's gains best, whereas supervising the deployed map, although the natural choice, transfers them worst when teacher and student start from different pretrained models. This gives a counter-intuitive rule: \emph{sample with the flow map, learn the velocity}. As a further benefit, this form applies to any teacher that defines a velocity, including multi-step ones, and to students initialized from multi-step models. On FLUX and SD3.5, a single few-step student consolidates three specialist teachers within 300 updates, matches or exceeds each on its own benchmark (e.g., OCR 0.883 versus 0.850 on FLUX), and outperforms both multi-reward reinforcement learning and LoRA merging.
