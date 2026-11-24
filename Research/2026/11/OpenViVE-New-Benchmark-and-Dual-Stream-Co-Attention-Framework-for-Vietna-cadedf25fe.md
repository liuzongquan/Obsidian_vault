---
title: "OpenViVE: New Benchmark and Dual-Stream Co-Attention Framework for Vietnamese Visual Entailment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30161"
tags: ["OpenViVE", "越南语", "视觉蕴含"]
---

# OpenViVE: New Benchmark and Dual-Stream Co-Attention Framework for Vietnamese Visual Entailment

发布首个大规模越南语视觉蕴含基准OpenViVE，含62,268对图文假设，并提出PhoBERT-ConvNeXt双流共注意力框架达84.84%准确率。

[阅读原文](https://arxiv.org/abs/2611.30161)

## 内容

arXiv:2611.30161v1 Announce Type: cross
Abstract: Visual Entailment (VE) determines whether a textual hypothesis is entailed, contradicted, or unverifiable from an image. However, existing VE benchmarks are largely English-centric and do not capture Vietnamese-specific linguistic distinctions or culturally grounded visual contexts. To address this gap, we introduce OpenViVE, the first large-scale native Vietnamese VE benchmark, containing 62,268 balanced image-hypothesis pairs from 10,378 culturally grounded images. OpenViVE is constructed using an Artifact-Aware Hybrid LLM-Human Pipeline that combines constrained generation, human validation, and PMI-guided refinement. The pipeline substantially reduces hypothesis-only shortcuts, with Contradiction accuracy dropping from 96% to 66% after artifact refinement. We further evaluate a dual-stream PhoBERT-ConvNeXt framework with bidirectional co-attention to align visual evidence with Vietnamese hypotheses. The framework achieves 84.84% accuracy and 84.90% macro-F1 on the test set, while PhoBERT consistently outperforms multilingual XLM-R variants. These results highlight the importance of language-specific encoding and explicit cross-modal interaction for Vietnamese VE.
