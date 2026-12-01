---
title: "Perception Modules Meet End-to-End Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38219"
tags: ["端到端驾驶", "感知蒸馏", "NAVSIM"]
---

# Perception Modules Meet End-to-End Driving

以感知模块作训练期教师压缩视觉token，在NAVSIM上一致提升六种端到端驾驶模型且推理开销极小。

[阅读原文](https://arxiv.org/abs/2611.38219)

## 内容

arXiv:2611.38219v1 Announce Type: cross
Abstract: This paper presents a method that bridges modular and end-to-end autonomous driving by using perception modules as training-time teachers to compress visual backbone tokens into compact, driving-focused representations, improving end-to-end driving models without requiring perception at inference. Concretely, we introduce two techniques: 1) semantic-segmentation guidance, which uses a gated autoencoder to remove driving-irrelevant background components from image patch tokens; and 2) object-detection guidance, which pulls together scene-level register tokens across driving scenes that share similar driving conditions in terms of detected objects and planned trajectories. Our methodology is agnostic to the driving model backbone, and we apply our techniques to six end-to-end driving models across ViT and ResNet-34 architectures. Extensive experiments on the NAVSIM benchmarks show that our method consistently improves all six models (+1.4 EPDMS on DrivoR and +1.0 on DiffusionDrive), while keeping inference overhead minimal.
