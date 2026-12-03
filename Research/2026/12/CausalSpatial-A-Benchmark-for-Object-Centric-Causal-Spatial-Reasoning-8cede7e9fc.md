---
title: "CausalSpatial: A Benchmark for Object-Centric Causal Spatial Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.13304"
tags: ["因果空间", "COW", "MLLM"]
---

# CausalSpatial: A Benchmark for Object-Centric Causal Spatial Reasoning

提出CausalSpatial诊断基准评估MLLM对物体运动后果的预测，发现人类84%而GPT-5仅54%，并提出COW通过生成假设动态视频外化模拟。

[阅读原文](https://arxiv.org/abs/2601.13304)

## 内容

arXiv:2601.13304v3 Announce Type: replace
Abstract: Humans can look at a static scene and instantly predict what happens next -- will moving this object cause a collision? We call this ability Causal Spatial Reasoning. However, current multimodal large language models (MLLMs) cannot do this, as they remain largely restricted to static spatial perception, struggling to answer "what-if" questions in a 3D scene. We introduce CausalSpatial, a diagnostic benchmark evaluating whether models can anticipate consequences of object motions across four tasks: Collision, Compatibility, Occlusion, and Trajectory. Results expose a severe gap: humans score 84% while GPT-5 achieves only 54%. Why do MLLMs fail? Our analysis uncovers a fundamental deficiency: models over-rely on textual chain-of-thought reasoning that drifts from visual evidence, producing fluent but spatially ungrounded hallucinations. To address this, we propose the Causal Object World model (COW), a framework that externalizes the simulation process by generating videos of hypothetical dynamics. With explicit visual cues of causality, COW enables models to ground their reasoning in physical reality rather than linguistic priors. We make the dataset and code publicly available here: https://github.com/CausalSpatial/CausalSpatial
