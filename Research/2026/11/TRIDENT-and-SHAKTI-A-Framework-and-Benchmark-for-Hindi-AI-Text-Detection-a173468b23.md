---
title: "TRIDENT and SHAKTI: A Framework and Benchmark for Hindi AI-Text Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41232"
tags: ["SHAKTI", "TRIDENT", "印地语检测"]
---

# TRIDENT and SHAKTI: A Framework and Benchmark for Hindi AI-Text Detection

发布印地语AI文本检测基准SHAKTI与基于往返翻译的TRIDENT框架，静态阈值变体表现最佳。

[阅读原文](https://arxiv.org/abs/2610.41232)

## 内容

arXiv:2610.41232v1 Announce Type: new
Abstract: As Large Language Models (LLMs) become increasingly multilingual, distinguishing human-written from AI-generated text is essential for maintaining information integrity. However, research remains English-centric, with limited benchmarks for low-resource languages such as Hindi. To address this gap, we introduce SHAKTI, a large-scale Hindi benchmark covering four genres, eight LLM families, multiple prompting strategies, and adversarial transformations. We evaluate its quality through human annotation and analyze linguistic, grammatical, and sentiment-based differences between human- and AI-generated texts. Building on these findings, we propose TRIDENT, a round-trip translation-based detection framework with three variants: TRIDENT-S (static threshold), TRIDENT-D (dynamic threshold), and TRIDENT-C (logistic regression using multi-distance RTT features). TRIDENT leverages semantic consistency between original and round-trip translated texts to identify AI-generated content. Extensive experiments show that TRIDENT outperforms conventional and supervised baselines, with TRIDENT-S achieving the best overall performance. Further evaluations across seven languages, adversarial settings, and unseen LLMs demonstrate its multilingual applicability and robustness, while highlighting sensitivity to the translation model.
