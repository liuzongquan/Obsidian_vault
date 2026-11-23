---
title: "When Are Images Needed in Multimodal Machine Translation? Text-Only Routing for On-Demand Visual Context"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27712"
tags: ["PreVIR", "多模态翻译", "视觉路由"]
---

# When Are Images Needed in Multimodal Machine Translation? Text-Only Routing for On-Demand Visual Context

论文提出轻量文本路由器PreVIR，在计算视觉特征前判断源文本是否足以消歧，在英中多模态翻译中显著减少视觉调用并保持质量。

[阅读原文](https://arxiv.org/abs/2611.27712)

## 内容

arXiv:2611.27712v1 Announce Type: new
Abstract: Image-guided multimodal machine translation (MMT) leverages visual context to resolve translation-relevant uncertainty. However, prevailing systems either process images unconditionally or apply gating only after visual encoding, leaving redundant visual computation unavoidable. To mitigate this computational overhead, routing decisions must rely on a pre-visual source signal. Crucially, surface-level ambiguity does not equate to visual dependence, as intra-sentence textual context often suffices for disambiguation. We therefore formulate visual invocation as source-text sufficiency prediction: determining exclusively from the source text whether translation-relevant uncertainty remains unresolved. To support this formulation, we construct a visual-dependency dataset with three fine-grained labels (no\_ambiguity, text\_resolved, and vision\_needed) and verify discriminative visual evidence for vision\_needed instances. We further propose PreVIR, a lightweight, backend-agnostic text-only router that selects between text-only and multimodal branches before computing visual features. Experiments on English-to-Chinese MMT demonstrate that PreVIR achieves a favorable COMET-budget trade-off relative to strong routing baselines. At its default operating point, it substantially reduces visual calls while maintaining translation quality comparable to always-on multimodal inference. Label-wise and case analyses show that this trade-off stems from distinguishing genuine visual dependency from contextually resolved ambiguity.
