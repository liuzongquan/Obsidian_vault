---
title: "VLA-Trace: Diagnosing Vision-Language-Action Models through Representation and Behavior Tracing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.30117"
tags: ["VLA-Trace", "VLA诊断", "CKA追踪"]
---

# VLA-Trace: Diagnosing Vision-Language-Action Models through Representation and Behavior Tracing

提出VLA-Trace诊断框架，用CKA、注意力消融与行为探针追踪VLA模型表征演化，发现两模型路由策略不同且细粒度语义遵循有限。

[阅读原文](https://arxiv.org/abs/2605.30117)

## 内容

arXiv:2605.30117v3 Announce Type: replace
Abstract: Understanding how Vision-Language-Action (VLA) models transform multimodal knowledge into embodied control remains an open challenge. We present VLA-Trace, a progressive diagnostic framework that analyzes VLA models through a unified evidence chain from representation dynamics to causal control attribution and behavioral manifestation. It specifically combines cross-modal and checkpoint-drift centered kernel alignment (CKA) to trace representation evolution, attention knockout interventions to identify modality-specific control pathways, and rollout-level behavioral probes to examine grounding, shortcut dependence, and semantic following. Experiments on $\pi\_{0.5}$ and OpenVLA reveal three key findings. First, the two models exhibit distinct modality-specific adaptation dynamics during VLA finetuning. Second, they rely on different multimodal routing strategies and layer-wise dependencies during action decoding. Third, although VLA policies excel at visually grounded trajectory generation, they remain limited in fine-grained semantic following. These findings highlight future directions for representation-preserving adaptation, causal VLA circuits, and compositional semantic control.
