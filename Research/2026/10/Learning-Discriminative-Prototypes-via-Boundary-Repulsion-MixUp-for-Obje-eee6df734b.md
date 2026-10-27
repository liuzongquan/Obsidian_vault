---
title: "Learning Discriminative Prototypes via Boundary Repulsion MixUp for Object Re-Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34305"
tags: ["PBR-ReID", "重识别", "原型学习"]
---

# Learning Discriminative Prototypes via Boundary Repulsion MixUp for Object Re-Identification

提出基于原型的重识别框架与边界排斥MixUp，把易混身份的类间边界几何作为显式学习目标。

[阅读原文](https://arxiv.org/abs/2610.34305)

## 内容

arXiv:2610.34305v1 Announce Type: new
Abstract: Object re-identification requires embeddings that are robust to intra-class variation in viewpoint, illumination, and occlusion, yet preserve sharp separation between visually similar identities. The hardest errors arise precisely where confusable identities meet, a region that pairwise losses shape only implicitly. We present PBR-ReID, a prototype-based framework that makes this inter-class geometry an explicit learning target. Each identity is represented by a learnable prototype jointly optimized with a DiNOv3 backbone and the resulting prototype similarity matrix reveals, at every training step, which identities are most confusable. On this signal we build Boundary Repulsion MixUp (BRM), a geometry-aware regularizer that converts standard MixUp's weakness into a discriminative signal. Rather than interpolating samples across confusable identities, which blurs the boundaries that matter most, BRM constructs an explicit boundary proxy between each confusable pair and repels their features away from it, converting boundary ambiguity into a discriminative signal. We adopt a two-stage training protocol consisting of a prototype warmup phase followed by EMA-stabilized joint fine-tuning. Extensive experiments on person and vehicle ReID benchmarks demonstrate strong performance, with thorough ablations confirming each component's contribution. Code is available at https://github.com/psaltaath/pbr-reid.
