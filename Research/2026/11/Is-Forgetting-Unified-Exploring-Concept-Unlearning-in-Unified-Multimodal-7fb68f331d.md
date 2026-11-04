---
title: "Is Forgetting Unified? Exploring Concept Unlearning in Unified Multimodal Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04467"
tags: ["UniForget", "概念遗忘", "统一多模态模型"]
---

# Is Forgetting Unified? Exploring Concept Unlearning in Unified Multimodal Models

提出UUBench与UniForget，实现生成与理解双路径联合概念遗忘，遗忘率达80%以上。

[阅读原文](https://arxiv.org/abs/2611.04467)

## 内容

arXiv:2611.04467v1 Announce Type: new
Abstract: Unified multimodal models (UMMs) integrate image generation and visual understanding, but are existing single-pathway unlearning methods sufficient to suppress target concepts across both? In this work, we study cross-pathway concept unlearning. Our goal is to prevent a model from both generating images of a target concept and identifying it in input images, while preserving other capabilities. To this end, we introduce UUBench, a diagnostic benchmark covering 30 target concepts and 60 semantically related neighboring concepts. Experiments on representative UMMs show that the evaluated single-pathway methods achieve limited joint forgetting: generation-side editors strongly suppress target generation but yield limited forgetting in visual understanding, while understanding-side baselines struggle to achieve substantial forgetting even in their own pathway. Their direct composition also yields limited joint forgetting. We therefore propose UniForget, achieving joint forgetting rates of 80.0% on BAGEL-7B-MoT and 92.7% on Janus-Pro-7B, outperforming representative baselines. Further analysis reveals trade-offs between joint forgetting and capability preservation.
