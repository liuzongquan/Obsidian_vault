---
title: "ManyBody: Towards Physics in Body-Aware Text-to-Motion Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00865"
tags: ["ManyBody", "文本生成动作", "物理仿真"]
---

# ManyBody: Towards Physics in Body-Aware Text-to-Motion Generation

发布ManyBody数据集，50个肌肉骨骼化身在物理仿真中执行972个带字幕动作，并提出物理指标与PoseForce基线。

[阅读原文](https://arxiv.org/abs/2612.00865)

## 内容

arXiv:2612.00865v1 Announce Type: new
Abstract: Text-to-motion models generate plausible movement, but for no one in particular: their output is a generic skeleton, with no mass and no contact with the ground. Three gaps stand in the way of physically meaningful generation: there are no data in which the same motions are performed by different bodies, no validated metrics to tell whether a motion fits its body, and no baselines for generating motion and forces from text. We address all three. ManyBody is a factorial dataset in which 50 musculoskeletal avatars perform the same 972 captioned motions in a physics simulator, driven by their own muscles. Its design gives a direct test of evaluation metrics: semantic metrics do not react when a motion is placed on the wrong body, while the physical metrics we propose respond in proportion to the error. Benchmarking four state-of-the-art models shows that, given the body, they learn its height and the size of its forces, but not how the feet meet the ground. Our reference model, PoseForce, closes most of this gap by retraining only the decoder with physical losses. The dataset and the code will be released.
