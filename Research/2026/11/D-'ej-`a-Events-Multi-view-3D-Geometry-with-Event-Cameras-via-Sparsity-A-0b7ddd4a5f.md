---
title: "D\\'ej\\`a-Events: Multi-view 3D Geometry with Event Cameras via Sparsity-Aware Adaptive Gating"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21302"
tags: ["Deja-Events", "事件相机", "多视图3D"]
---

# D\'ej\`a-Events: Multi-view 3D Geometry with Event Cameras via Sparsity-Aware Adaptive Gating

从RGB前馈模型蒸馏出仅用事件的多视图深度、位姿与点图预测模型，加稀疏感知自适应门控，DSEC误差减半且参数约为十分之一。

[阅读原文](https://arxiv.org/abs/2611.21302)

## 内容

arXiv:2611.21302v1 Announce Type: new
Abstract: Event cameras keep capturing structure where conventional cameras blur or saturate, which makes them attractive for 3D perception in fast or poorly lit scenes. Event datasets with dense 3D ground truth, however, are far smaller and less diverse than the image collections behind feed-forward 3D reconstruction models. We present D\'ej\`a-Events, an event-only model that predicts depth, camera pose and pointmaps from multiple views in a single forward pass. Rather than relying on scarce 3D labels, we distil it from D\'ej\`a View, a feed-forward RGB model that refines its tokens by repeatedly applying one shared transformer block. On paired RGB and event recordings, the event student learns to reproduce the frozen teacher's final tokens, which requires no depth or pose ground truth and trains only about 1% of its parameters. Because events are dense at edges and moving texture but nearly absent in textureless regions, we further introduce sparsity-aware adaptive gating, which adapts the shared block's gates to events and adjusts them per patch by event density, so that accuracy holds as refinement steps are added. Trained only on simulated data, D\'ej\`a-Events achieves the lowest pointmap error among the event-based methods we evaluate, on EventScape and zero-shot on the real MVSEC and DSEC datasets. On DSEC it halves the error of the strongest baseline (0.15 vs. 0.30 AbsRel) with about a tenth of its parameters. It also has the lowest depth error on EventScape and DSEC and the lowest trajectory error on EventScape.
