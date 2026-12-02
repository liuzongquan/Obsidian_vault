---
title: "Spike and Stop Early: Neuromorphic-Friendly End-to-End Driving with Risk-Aware Adaptive Ticks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00943"
tags: ["SpikeFuser", "脉冲神经网络", "端到端驾驶"]
---

# Spike and Stop Early: Neuromorphic-Friendly End-to-End Driving with Risk-Aware Adaptive Ticks

提出脉冲相机-LiDAR融合Transformer SpikeFuser，自适应tick数量在CARLA Longest6取得44.8驾驶分数，估计能耗约为稠密模型18%。

[阅读原文](https://arxiv.org/abs/2612.00943)

## 内容

arXiv:2612.00943v1 Announce Type: new
Abstract: Camera-LiDAR fusion transformers run at every control cycle in end-to-end autonomous driving, where onboard compute energy is limited. Spiking neural networks can reduce energy use on neuromorphic hardware by replacing multiply-accumulate operations with sparse accumulations. However, fixed-tick spiking transformers use the same number of synchronous updates for every frame, whether the road ahead is empty or a vehicle cuts in. We present SpikeFuser, a spiking camera-LiDAR fusion transformer for end-to-end driving, and evaluate it in closed loop. Its encoders, multi-scale fusion transformers, and perception decoders are spike-driven. Its attention mechanism replaces softmax with base-2 weights derived from integer spike scores and requires no exponential operations, divisions, or layer normalization. SpikeFuser also adapts the number of ticks per frame without retraining its backbone. An exit head reads the frozen backbone after two of four ticks. A geometric rule uses the planned path and the controller's brake decision to determine whether to run the remaining two ticks. On the CARLA Longest6 benchmark, the four-tick model achieves a driving score of 44.8 at an estimated 28.4 mJ per frame, using about 18% of the compute energy of its dense counterpart. Its driving score is comparable to that of the released TransFuser checkpoint evaluated in the same pipeline (42.0) and to the reported TransFuser scores (42.5 for a single model and 47.3 +/- 5.7 for an ensemble). Adaptive ticks reduce estimated compute energy by a further 27% while achieving a driving score of 44.1. Code is available at https://github.com/Aref7792/Spikefuser.
