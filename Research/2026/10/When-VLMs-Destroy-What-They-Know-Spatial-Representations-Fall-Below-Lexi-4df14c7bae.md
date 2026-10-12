---
title: "When VLMs Destroy What They Know: Spatial Representations Fall Below Lexical Priors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13910"
tags: ["EICS", "空间关系", "VLM表征"]
---

# When VLMs Destroy What They Know: Spatial Representations Fall Below Lexical Priors

提出EICS指标与CASP-VL基准，发现VLM对空间关系的编码远弱于词汇信息，全局池化后关系信息丢失。

[阅读原文](https://arxiv.org/abs/2610.13910)

## 内容

arXiv:2610.13910v1 Announce Type: new
Abstract: Vision-Language Models (VLMs) increasingly analyze and reason about images, yet it remains unclear whether their internal representations faithfully encode the structured relations required for such reasoning. We introduce EICS (Evaluation-Invariant Concept Stability), a metric for testing whether representations consistently encode concepts under controlled one-concept interventions, and CASP-VL (Causally controlled Spatial Perturbations for Vision-Language models), a benchmark of causally controlled spatial perturbations derived from Visual Genome scene graphs. Across multiple VLM architectures, we find that spatial relations are represented substantially less faithfully than lexical information, even when the same models score well above chance on compositional benchmarks. Further analysis shows that the relation is identifiable at the predicate's own tokens but is lost when the sentence is aggregated into a global representation, whether through the (EOS) token or by mean pooling. These findings reveal a systematic failure invisible to output-based evaluation: VLMs do not preserve, in the representation used downstream, relational information that is present in their own input.
