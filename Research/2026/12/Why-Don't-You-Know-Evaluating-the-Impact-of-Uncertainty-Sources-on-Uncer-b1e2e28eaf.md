---
title: "Why Don't You Know? Evaluating the Impact of Uncertainty Sources on Uncertainty Quantification in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.10495"
tags: ["不确定性量化", "UQ方法", "来源分类"]
---

# Why Don't You Know? Evaluating the Impact of Uncertainty Sources on Uncertainty Quantification in LLMs

构建人工校验数据集，区分知识缺口、输出波动与输入歧义三类不确定性来源，系统评估现有UQ方法。

[阅读原文](https://arxiv.org/abs/2604.10495)

## 内容

arXiv:2604.10495v3 Announce Type: replace
Abstract: As Large Language Models (LLMs) are increasingly deployed in real-world applications, reliable uncertainty quantification (UQ) becomes critical for safe and effective use. Most existing UQ approaches for LLMs aim to produce a single confidence score -- for example, estimating the probability that a model's answer is correct. However, uncertainty in natural language tasks arises from multiple distinct sources, including model knowledge gaps, output variability, and input ambiguity, which have different implications for system behavior and user interaction. In this work, we study how the source of uncertainty impacts the behavior and effectiveness of existing UQ methods. To enable controlled analysis, we construct a human-validated dataset that introduces distinct uncertainty sources in a controlled way, enabling the first systematic evaluation of how uncertainty source affects UQ method behavior. Our experiments reveal that method families fail in predictable, source-specific ways, and that no single method reliably handles all sources. These findings highlight the need for uncertainty-aware methods that explicitly account for the source of uncertainty in LLMs.
