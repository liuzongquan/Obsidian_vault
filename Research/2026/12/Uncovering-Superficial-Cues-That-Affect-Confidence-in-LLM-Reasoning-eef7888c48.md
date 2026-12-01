---
title: "Uncovering Superficial Cues That Affect Confidence in LLM Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.05757"
tags: ["过度自信", "n-gram分析", "推理置信度"]
---

# Uncovering Superficial Cues That Affect Confidence in LLM Reasoning

用回归分析定位与推理置信度相关的n-gram，发现模型推理时仍过度自信，且相关短语与测试时扩写提示重合。

[阅读原文](https://arxiv.org/abs/2604.05757)

## 内容

arXiv:2604.05757v2 Announce Type: replace
Abstract: While explicit reasoning improves the performance of large language models (LLMs), their responses are often overconfident, even though they include linguistic expressions demonstrating uncertainty. Many studies have attempted to mitigate model overconfidence, whereas it has not been investigated what linguistic expressions influence confidence in reasoning. To address this gap, our work identifies what linguistic expressions are related to confidence. Specifically, we apply regression analysis with confidence as the dependent variable to quantify the relationship between individual $n$-grams and model confidence. Across multiple models and QA benchmarks, we show that LLMs remain overconfident when reasoning is involved and attribute this behavior to specific linguistic expressions. Interestingly, several of the extracted expressions coincide with cue phrases intentionally inserted during test-time scaling to improve reasoning performance. These tendencies are consistent across multiple analyses, indicating that the $n$-grams do not depend on the downstream task. Moreover, we show that the $n$-grams affecting confidence do not always align with human intuition, highlighting the importance of identifying confidence-related $n$-grams.
