---
title: "Multilingual Reasoning Cascades Need More Context"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.27306"
tags: ["翻译级联", "多语言推理", "上下文注入"]
---

# Multilingual Reasoning Cascades Need More Context

提出无需训练的上下文感知翻译级联，在285种语言九个基准上对开放式生成显著提升。

[阅读原文](https://arxiv.org/abs/2606.27306)

## 内容

arXiv:2606.27306v2 Announce Type: replace
Abstract: Translation cascades for reasoning translate the query from another language to English, reason in English, and translate the answer back to the original language. This is a competitive approach to multilingual reasoning, but structurally lossy, since each stage discards information later stages may need, including cues for cultural grounding, register, and disambiguation. We examine the benefits of a simple and training-free intervention: a context-aware translation cascade, which additionally provides the original question, the English translated question, and the reasoning trace to the context of the final translation module. We evaluate gains across nine multilingual benchmarks including various task types, three backbone models, and 285 high-, mid-, and low-resource languages, and demonstrate strong gains for open-ended generation across models and resource regimes. We show that the original language question carries most of the beneficial context. Our study emphasizes the need to better design information flow in machine translation cascades for mitigating error propagation, and provides a simple and actionable default strategy: preserve the original user question until the end of the pipeline.
