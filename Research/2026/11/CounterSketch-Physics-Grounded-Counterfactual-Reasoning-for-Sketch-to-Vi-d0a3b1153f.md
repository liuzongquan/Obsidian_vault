---
title: "CounterSketch: Physics-Grounded Counterfactual Reasoning for Sketch-to-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04244"
tags: ["CounterSketch", "反事实推理", "素描动画"]
---

# CounterSketch: Physics-Grounded Counterfactual Reasoning for Sketch-to-Video Generation

提出物理约束反事实素描动画框架，将假设语句转成可验证的物体轨迹再生成视频。

[阅读原文](https://arxiv.org/abs/2611.04244)

## 内容

arXiv:2611.04244v1 Announce Type: new
Abstract: Counterfactual sketch animation explores how a static sketch evolves under a hypothetical intervention. We present CounterSketch, a physics-grounded framework that transforms natural-language ``What if...?'' queries into physically plausible sketch animations. The framework integrates VLM-guided scene grounding, causal event-chain reasoning, constraint-based trajectory generation, and verification. It models physical transitions to update the scene graph, computes continuous object trajectories, and validates them against physical, geometric, and semantic constraints. The verified trajectories are then projected into object-level motion bounding boxes to guide downstream sketch-video synthesis. Experiments on CounterSketchBench (80 questions) demonstrate that physics-grounded trajectories provide stronger motion guidance than direct VLM predictions.
