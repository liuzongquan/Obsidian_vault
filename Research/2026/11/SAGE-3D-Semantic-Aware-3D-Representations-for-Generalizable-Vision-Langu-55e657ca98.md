---
title: "SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36815"
tags: ["SAGE-3D", "3D VLA", "LIBERO-Spatial"]
---

# SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models

提出语义感知3D VLA框架SAGE-3D，用3D推理Token调制动作头，LIBERO-Spatial达100%成功率。

[阅读原文](https://arxiv.org/abs/2611.36815)

## 内容

arXiv:2611.36815v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) models have shown strong potential for language-conditioned robotic manipulation, but their reliance on 2D visual backbones limits precise reasoning about depth, spatial relations, and contact-rich actions. We propose SAGE-3D, a semantic-aware 3D VLA framework that aligns geometric structure with task semantics for instruction-conditioned action prediction. Motivated by representation analysis, our key insight is that effective 3D VLA policies require both transferable geometric cues and instruction-relevant semantic grounding: geometry should not be injected as an isolated modality, but organized around objects, relations, and affordances relevant to the task. To realize this, SAGE-3D introduces a 3D Semantic-Aware Feature Generator (SAFG), which integrates RGB semantics, depth information, and task instructions to produce 3D Reasoning Tokens. These tokens are injected into the action head through a FiLM-based geometry-conditioned decoder, allowing semantic-aware spatial context to directly modulate action generation. Extensive experiments in simulation and real-world manipulation show that SAGE-3D improves overall benchmark performance and training efficiency, with the largest gains on spatially demanding tasks. Notably, SAGE-3D reaches 100% success on LIBERO-Spatial, establishing a new state-of-the-art result and, to our knowledge, the first result to saturate this benchmark.
