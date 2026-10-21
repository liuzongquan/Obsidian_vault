---
title: "Touch-JEPA: Tactile Representation Learning from Hand-Object Video with Limited Tactile Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28519"
tags: ["Touch-JEPA", "触觉表征", "手物视频"]
---

# Touch-JEPA: Tactile Representation Learning from Hand-Object Video with Limited Tactile Supervision

Touch-JEPA从手物视频自监督学习触觉表征，有限触觉监督进一步提升接触估计。

[阅读原文](https://arxiv.org/abs/2610.28519)

## 内容

arXiv:2610.28519v1 Announce Type: new
Abstract: Understanding contact and tactile magnitude in hand-object interaction is a key step toward physically intelligent systems, yet learning such representations is limited by the cost and restricted coverage of tactile measurements. We present Touch-JEPA, a framework for learning tactile representations from hand-object videos with limited tactile supervision. We first introduce a self-supervised pretraining objective that learns from video alone without tactile supervision. Using video-derived hand geometry, Touch-JEPA predicts masked visual features at corresponding hand-surface locations from spatial and temporal context, encouraging the representation to capture latent contact dynamics. We then extend this formulation to joint representation learning, where masked prediction is applied to all videos while tactile supervision is available only for a labeled subset, grounding the shared representation in measured contact and magnitude. With self-supervised pretraining alone, simple supervised readouts on frozen Touch-JEPA features outperform supervised baselines in contact discrimination and tactile magnitude estimation across three human-hand benchmarks, and transfer to robotic hands without robot tactile training data. Joint learning with limited tactile supervision further improves contact and magnitude estimation on the human-hand benchmarks. Together, these results show that hand-object video can provide scalable self-supervision for tactile representation learning, while limited tactile measurements provide complementary physical grounding.
