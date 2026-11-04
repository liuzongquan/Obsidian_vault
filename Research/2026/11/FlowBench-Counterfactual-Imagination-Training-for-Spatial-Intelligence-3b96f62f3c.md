---
title: "FlowBench: Counterfactual Imagination Training for Spatial Intelligence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03937"
tags: ["FlowBench", "反事实想象", "Qwen3-VL"]
---

# FlowBench: Counterfactual Imagination Training for Spatial Intelligence

提出反事实空间想象能力与FlowBench，微调Qwen3-VL-8B在仿真中提升29.5个百分点。

[阅读原文](https://arxiv.org/abs/2611.03937)

## 内容

arXiv:2611.03937v1 Announce Type: new
Abstract: Humans imagine scene changes under hypothetical motions, an ability central to spatial reasoning and robotic planning. However, this capability remains underexplored in vision-language models and world models. We formalize this capability as Counterfactual Spatial Imagination (CSI) and introduce FlowBench, a resource for training and evaluating both, with 428K training examples spanning simulated and real-world scenes, household environments and tabletop manipulation, and diverse question types. A scalable, fully automatic pipeline pairs each hypothetical motion with spatial questions and, in simulation, exact outcome frames and optical flow. For VLMs, proprietary models exhibit an imagination gap, performing worse when motion outcomes must be inferred than when observed, and open-source models perform near chance; fine-tuning Qwen3-VL-8B on FlowBench-Sim-Train raises its accuracy by 29.5 percentage points in simulation and 16.9 on real images, a strong sim-to-real transfer. For world models, training on FlowBench-Sim improves text-to-flow prediction for all four model families we test, raising the accuracy of Psi-0.6 from 52.1% to 61.7%. FlowBench thus serves as a training and evaluation resource for both. Code and datasets are released at https://github.com/liuyifan22/FlowBench.
