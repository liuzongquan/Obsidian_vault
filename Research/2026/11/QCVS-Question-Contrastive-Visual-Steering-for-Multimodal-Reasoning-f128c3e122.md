---
title: "QCVS: Question-Contrastive Visual Steering for Multimodal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09982"
tags: ["QCVS", "视觉引导", "多模态推理"]
---

# QCVS: Question-Contrastive Visual Steering for Multimodal Reasoning

提出问题对比视觉引导QCVS，通过双差分激活探测分离任务相关方向并进行双阈值门控更新，在Qwen3.5和DeepSeek-VL2上实现最高13.98%修复率。

[阅读原文](https://arxiv.org/abs/2611.09982)

## 内容

arXiv:2611.09982v1 Announce Type: new
Abstract: Inference-time steering in vision-language models often entangles query-relevant reasoning dynamics with low-level perceptual noise, causing collateral degradation on correct predictions. We propose Question-Contrastive Visual Steering (QCVS) to isolate task-specific intervention directions via double-differential activation probing. By contrasting spatial layout perturbations under the target query against a generic description reference, QCVS cancels task-agnostic visual artifacts without ground-truth supervision. A dual-threshold gating mechanism then evaluates relative interaction strength and signal amplitude, selectively applying a single bounded hidden-state update only when necessary. Empirical evaluations across multiple scales of Qwen3.5 (2B to 9B) and DeepSeek-VL2 on DynaMath and We-Math demonstrate that QCVS achieves state-of-the-art accuracy gains under sparse coverage (approximately 22%-30%). Crucially, QCVS yields repair rates up to 13.98% while suppressing collateral damage down to 0.41%, proving high intervention precision and computational efficiency.
