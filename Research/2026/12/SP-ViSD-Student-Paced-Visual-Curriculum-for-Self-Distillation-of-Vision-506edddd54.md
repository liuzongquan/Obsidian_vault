---
title: "SP-ViSD: Student-Paced Visual Curriculum for Self-Distillation of Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03875"
tags: ["SP-ViSD", "自蒸馏", "视觉课程"]
---

# SP-ViSD: Student-Paced Visual Curriculum for Self-Distillation of Vision-Language Models

SP-ViSD让学生模型按注意力自行设计掩码视觉课程做在线自蒸馏，Qwen3-VL各规模均优于基线。

[阅读原文](https://arxiv.org/abs/2612.03875)

## 内容

arXiv:2612.03875v1 Announce Type: new
Abstract: On-policy self-distillation (OPSD) enables vision-language models to improve without external teachers or rewards, providing dense token-level supervision on their own responses. However, it requires an informative asymmetry between a self-teacher and a student with shared parameters, which visual OPSD commonly obtains from privileged information, an input given only to the self-teacher such as crops of annotated evidence regions. When only image-question pairs are given, existing methods instead rely on fixed or stochastic views set before training, which follow neither the evidence nor the evolving student. Interestingly, our analysis shows that the response attention of the student already localizes such evidence without region-level supervision. Building on this finding, we propose Student-Paced Visual Curriculum for Self-Distillation (SP-ViSD), which lets the evolving student design its own visual curriculum: a negative reference view starts fully masked and reveals the least-attended regions first at a pace set by student feedback. Since this target differs from the student only on a few candidates that softmax-based divergences barely register, we further propose C(SD)$^2$, which reweights Concrete Score Distillation toward the candidates whose prediction changes under the mask. Across Qwen3-VL and Qwen3.5 at 2B and 4B scales, SP-ViSD improves every base model and outperforms evidence-agnostic visual OPSD methods on average in most settings.
