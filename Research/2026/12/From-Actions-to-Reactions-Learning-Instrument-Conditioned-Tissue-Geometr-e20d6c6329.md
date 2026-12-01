---
title: "From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39936"
tags: ["SurgReact", "手术世界模型", "组织反应"]
---

# From Actions to Reactions: Learning Instrument-Conditioned Tissue Geometry for Surgical World Modeling

提出SurgReact先预测器械轨迹和组织点图反应，再生成未来手术视频，提升视频质量与器械组织交互保真度。

[阅读原文](https://arxiv.org/abs/2611.39936)

## 内容

arXiv:2611.39936v1 Announce Type: new
Abstract: Surgical world models predict future surgical observations from visual history and instrument actions, supporting surgical simulation and robot learning. However, existing approaches often prioritize instrument motion and visual fidelity, leaving the resulting tissue reactions implicit in video synthesis. We present SurgReact, a surgical world model that explicitly models tissue reactions before generating future video. Our key idea is to predict tissue responses as pointmaps, allowing deformation to be directly learned and supervised before appearance synthesis. SurgReact first forecasts instrument trajectories and transports the observed instrument surface to construct future instrument pointmaps. An action-conditioned tissue reaction predictor then combines future instrument geometry with historical tissue observations, constructs a geometric reference, and learns coordinate refinements to capture how tissue reacts to instrument motion. The resulting pointmaps guide video generation, while teacher--student distillation helps the generator use imperfect predicted geometry. Experiments demonstrate state-of-the-art video quality and instrument--tissue interaction fidelity on the evaluated benchmarks. Furthermore, SurgReact-generated data improves downstream policy performance, demonstrating its value as a source of training experience for robot learning.
