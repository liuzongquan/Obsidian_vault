---
title: "Flow2Act: Learning to Act through Geometrically Grounded Motion Anticipation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39834"
tags: ["Flow2Act", "VLA", "运动预测"]
---

# Flow2Act: Learning to Act through Geometrically Grounded Motion Anticipation

用几何接地的运动预测监督VLA未来查询，在四个骨干与三个仿真基准上提升操作成功率。

[阅读原文](https://arxiv.org/abs/2611.39834)

## 内容

arXiv:2611.39834v1 Announce Type: cross
Abstract: Successful manipulation requires understanding scene geometry and anticipating how scene points will move during interaction. Action imitation supervises robot commands, but does not explicitly shape the vision-language-action (VLA) model's representations of these spatial and temporal relationships. We present Flow2Act, a framework that uses geometrically grounded motion anticipation to condition action generation. Within a pretrained VLA, learnable future queries integrate current visual features with sparse observations from previous replanning steps. A frozen geometry teacher grounds the visual features via distillation, while paired 2D trajectories and relative-scale 3D displacement targets supervise the queries to anticipate where current scene anchors will move over the action horizon. The same query representations condition the native action generator through their layer-wise key-value states, providing a shared pathway for motion prediction and control. At deployment, Flow2Act uses only RGB observations, robot states, and decision history, without teacher networks and dense prediction heads. Evaluations across four pretrained VLA backbones and three simulation benchmarks show aggregate success gains over the corresponding base policies, complemented by experiments on six real-world manipulation tasks.
