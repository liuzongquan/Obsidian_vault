---
title: "Adaptive Conformal Prediction for Improving Factuality of Generations by Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.13991"
tags: ["共形预测", "事实性", "不确定性"]
---

# Adaptive Conformal Prediction for Improving Factuality of Generations by Large Language Models

提出面向LLM的自适应共形预测，实现提示相关校准，在保持边际覆盖的同时提升条件覆盖率。

[阅读原文](https://arxiv.org/abs/2604.13991)

## 内容

arXiv:2604.13991v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are prone to generating factually incorrect outputs. Recent work has applied conformal prediction to provide uncertainty estimates and statistical guarantees for the factuality of LLM generations. However, existing approaches are typically not prompt-adaptive, limiting their ability to capture input-dependent variability. As a result, they may filter out too few items (leading to over-coverage) or too many (under-coverage) for a given task or prompt. We propose an adaptive conformal prediction approach that extends conformal score transformation methods to LLMs, with applications to long-form generation and multiple-choice question answering. This enables prompt-dependent calibration, retaining marginal coverage guarantees while improving conditional coverage. In addition, the approach naturally supports selective prediction, allowing unreliable claims or answer choices to be filtered out in downstream applications. We evaluate our approach on multiple white-box models across diverse domains and show that it significantly outperforms existing baselines in terms of conditional coverage.
