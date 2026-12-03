---
title: "Where Does Composition Break? Diagnosing Vision-Language Models One Primitive at a Time"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.31456"
tags: ["SCoDA", "组合性", "VLM诊断"]
---

# Where Does Composition Break? Diagnosing Vision-Language Models One Primitive at a Time

提出SCoDA诊断框架，用24.6K组合描述与152K分解描述分离基元识别和整合差距，在15个VLM中发现自负载导致性能随基元数量增加而下降。

[阅读原文](https://arxiv.org/abs/2609.31456)

## 内容

arXiv:2609.31456v2 Announce Type: replace
Abstract: Vision-language models (VLMs) have often been seen to struggle with compositional reasoning. Many targeted training methods have shown improvements on existing compositional benchmarks. However, these benchmarks evaluate captions only in their composed form: when a model fails, they cannot tell whether it failed to recognize a primitive or simply lost it within the full caption. To separate these failures, we introduce SCoDA, a controlled diagnostic framework. By pairing 24.6K composed captions with 152K decomposed counterparts under matched perturbations, we measure recognition (accuracy on primitives) and the integration gap (the cost of going from individual parts to whole caption). While all evaluated methods improve on existing compositionality benchmarks, SCoDA finds that benchmark gains can hide integration costs: the top-scoring model improves recognition but widens the integration gap over CLIP itself, while lower-scoring models narrow the integration gap. However, none eliminates the performance degradation by increased caption complexity. To further analyze this degradation, SCoDA introduces primitive-targeted negatives for objects, attributes, and relations across 82K image-caption pairs. We find a consistent pattern across 15 VLMs, including standard contrastive, explicitly trained compositional, non-contrastive, and generative models: each primitive degrades with an increase in its own primitive count (self-load), while an increase in the count of other primitives has little or a slightly positive effect (cross-load). Our findings highlight the need to move beyond aggregate benchmark scores. Hence, we establish primitive recognition, compositional integration, and robustness to increasing complexity as critical dimensions for evaluating future compositional learning methods.
