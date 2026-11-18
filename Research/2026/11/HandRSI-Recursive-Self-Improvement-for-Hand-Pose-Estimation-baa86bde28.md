---
title: "HandRSI: Recursive Self-Improvement for Hand Pose Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22164"
tags: ["HandRSI", "手部姿态", "编码智能体"]
---

# HandRSI: Recursive Self-Improvement for Hand Pose Estimation

用编码智能体递迭改进推理管线并配合选择性蒸馏，五轮后HOT3D的MPJPE-p降35%、抖动减半。

[阅读原文](https://arxiv.org/abs/2611.22164)

## 内容

arXiv:2611.22164v1 Announce Type: new
Abstract: Egocentric 3D hand pose estimators still miss hands at the image border, misplace occluded hands and jitter. Such failures are usually fixed by hand-written inference refinements and by fine-tuning, two interdependent steps that are tuned separately. We present HandRSI, a recursive self-improvement framework for a hand pose system that consists of a video estimator and its executable inference harness. In each round, coding agents refine the harness, and a change is accepted only if it improves a composite of all ten benchmark metrics on held-out data without significantly regressing any of them. The accepted harness then guides the estimator through selective distillation, which supervises hand presence and temporal consistency on frames without ground truth, while ground truth supervises pose. Since the updated estimator may change which refinements remain useful, the harness is re-validated on it. Starting from the released ACE-Ego-Hand model, five rounds reduce MPJPE-p by 35% on HOT3D and 11% on ARCTIC and roughly halve jitter. On HOT3D, HandRSI's MPJPE-p is 16% lower than that of ACE-Ego-Hand fine-tuned on the same ground truth. Under a unified protocol, it outperforms nine re-run published methods on all ten metrics of both benchmarks. Hypervolume selection on the accuracy-speed front yields Lite, Medium and Heavy systems running at 20.7 to 41.1 FPS. This report gives the full method, every stage of every round and the complete protocol. Code, evaluator, harnesses and weights are public.
