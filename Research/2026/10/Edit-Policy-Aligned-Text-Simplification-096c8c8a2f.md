---
title: "Edit Policy-Aligned Text Simplification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.06228"
tags: ["文本简化", "LLM-Judge", "策略对齐"]
---

# Edit Policy-Aligned Text Simplification

用LLM-Judge自动构建符合简化策略的训练数据，小规模开源模型在句级与文档级简化上可比或超过GPT-5。

[阅读原文](https://arxiv.org/abs/2512.06228)

## 内容

arXiv:2512.06228v2 Announce Type: replace
Abstract: Text simplification aims to modify documents and sentences to make them easier to read and understand while preserving their meanings. Different applications require distinct simplification policies, e.g., lexical-oriented simplification and overall rewriting while trading off detail for simplicity. However, achieving such policy-driven control remains an open challenge. In this work, we introduce a simple yet powerful approach that leverages Large Language Model-as-a-Judge (LLM-Judge) to automatically construct policy-aligned training data, removing the need for costly human annotation or parallel corpora. Our method enables the construction of simplification models that adapt to diverse simplification policies at both the sentence and document levels. Remarkably, small-scale open-source LLMs match or surpass GPT-5, as verified by both automatic metrics and edit analysis. The consistent improvements across model families and sizes demonstrate the robustness of our approach.
