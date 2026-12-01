---
title: "Where Have I Been? Benchmarking Trajectory-Level Spatial Reasoning in Egocentric Walkthroughs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40471"
tags: ["Retrace", "轨迹空间推理", "第一视角"]
---

# Where Have I Been? Benchmarking Trajectory-Level Spatial Reasoning in Egocentric Walkthroughs

发布Retrace基准，含8458道题评估第一视角轨迹级空间推理，并提出Tracer基线。

[阅读原文](https://arxiv.org/abs/2611.40471)

## 内容

arXiv:2611.40471v1 Announce Type: new
Abstract: Understanding an egocentric walkthrough requires recognizing places across viewpoints, distinguishing repeated visits, and tracking the route between them. However, a correct final answer alone cannot establish whether a model correctly identifies these intermediate facts. To evaluate this trajectory-level spatial reasoning, we introduce Retrace, a benchmark comprising 8,458 multiple-choice questions across seven task types over 153 ScanNet++ walkthroughs. Its core is a shared reference trace that links video frames to human-reviewed places, distinct visits in temporal order, and observed transitions. This reference supports the evaluation of explicit spatial predictions alongside final answers alone, including place reconstruction, routing, and the observations identified as return visits. We also introduce Tracer, a trace-generating baseline that combines appearance, geometry, and camera pose features, using reference trace supervision to predict task-relevant spatial facts before answering. On the scene-disjoint test set, Tracer reaches 56.6% answer accuracy with a 1.7B language model backbone, compared with 49.9% for the best of nine zero-shot general-purpose MLLMs and 49.1% for the best of 3D-aware baselines. Beyond answer accuracy, further analysis on Retrace reveals that correct answers can accompany intermediate reasoning traces with incorrect place or turn sequences, as observed in both Tracer and other baselines.
