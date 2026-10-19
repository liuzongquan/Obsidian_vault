---
title: "Look, Reason, Draw a Region: Recursive Refinement for Spatial Context Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23302"
tags: ["Spatial-TRM", "递归推理", "空间上下文"]
---

# Look, Reason, Draw a Region: Recursive Refinement for Spatial Context Prediction

提出仅11.2M可训练参数的递归模型Spatial-TRM，RoboSpatial-Home上下文准确率29.51%，较单步基线提升9点。

[阅读原文](https://arxiv.org/abs/2610.23302)

## 内容

arXiv:2610.23302v1 Announce Type: new
Abstract: Spatial context prediction requires visual grounding and spatial reasoning to identify vacant regions relative to objects in a scene. Spatial relationships and physical constraints remain challenging for large vision-language models (VLMs). Recursive reasoning has demonstrated strong performance on discrete and abstract reasoning tasks, motivating its use for improving spatial context prediction in natural images. Weight sharing enables higher accuracy with a small trainable parameter count. We introduce Spatial-TRM, a compact recursive model with frozen vision-language features, a convex region decoder, and just 11.2M trainable parameters. This weight-tied reasoner supports six spatial relationships, three reference frames, and open-vocabulary anchor objects. On the RoboSpatial-Home benchmark, Spatial-TRM achieves 29.51% context accuracy, a gain of 9.02 percentage points (44.0% relative) over a separately trained single-step model with the same parameter count. Including the frozen encoders, the model has 877.8M total parameters, approximately $15\times$ fewer than the reported 13B size of RoboPoint. These results show that repeated refinement improves spatial context prediction from pretrained vision-language features at a fixed trainable parameter count on this benchmark.
