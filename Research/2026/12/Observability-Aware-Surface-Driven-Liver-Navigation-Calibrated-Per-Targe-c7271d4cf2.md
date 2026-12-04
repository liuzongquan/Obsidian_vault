---
title: "Observability-Aware Surface-Driven Liver Navigation: Calibrated Per-Target Certificates and Sensing Decisions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04794"
tags: ["肝脏导航", "可观测性证书", "术中超声"]
---

# Observability-Aware Surface-Driven Liver Navigation: Calibrated Per-Target Certificates and Sensing Decisions

提出逐目标可校准误差证书与传感决策，体模测试95%覆盖率0.954，但活体猪预注册检验未通过。

[阅读原文](https://arxiv.org/abs/2612.04794)

## 内容

arXiv:2612.04794v1 Announce Type: new
Abstract: Objective: Surface-driven liver navigation estimates where hidden targets moved but not, per target, whether the estimate can be trusted, whether more surface data could help, or what to measure instead. We answer these three questions with measured error rates. Methods: Nested Gaussian conditioning of a finite-element registration posterior splits each target's uncertainty into an access floor, a model-error floor, a sensor-limited and an acquisition-limited part, each mapped to an action: escalate to a subsurface modality, improve the model, improve sensing, or acquire more views. The probability that the error is within a tolerance certifies the target, and an identifiability rule states which error terms surface data can calibrate. Certificates and calls were tested on real phantom deformation from two sources, an independent nonlinear simulator and one porcine liver in vivo, with pre-registered criteria. Results: On an independent laboratory's phantoms (pre-registered; simulated surface crops), 95% coverage was 0.954, and 1.3% of targets certified at 5mm exceeded 5mm, against 7.3% of all targets. Small anterior views broke the certificates through rigid-pose ambiguity; larger views restored them. In simulation, calls made before incision held and goal-oriented views beat strain-energy guidance. In vivo, the pre-registered test failed. Conclusion: Per-target certificates can be calibrated and turned into sensing decisions, but only with interior error calibrated on comparable tissue and a view that fixes the rigid pose. Significance: The method gives surfacedriven navigation a per-target test of whether surface data suffice and of what to measure next, such as intraoperative ultrasound.
