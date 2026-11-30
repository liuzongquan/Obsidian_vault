---
title: "Large Language Model Failures from Hallucination to Homogenization Are Different Facets of Miscalibration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35167"
tags: ["校准", "幻觉", "输出同质化"]
---

# Large Language Model Failures from Hallucination to Homogenization Are Different Facets of Miscalibration

提出统一框架把幻觉、输出同质化与不当拒答视为概率、语义、分布与元认知四类校准失配，主张将校准指标纳入基准常规报告。

[阅读原文](https://arxiv.org/abs/2611.35167)

## 内容

arXiv:2611.35167v1 Announce Type: new
Abstract: We argue that calibration should become a primary evaluation and optimization target for large language models (LLMs). Failures typically studied in isolation, from confident hallucinations and homogenized outputs to inappropriate refusals, can all be understood as different facets of miscalibration. We propose a unified framework distinguishing four types: probabilistic, where generated samples fail to match a specified distribution; semantic, where confidence does not reflect correctness; distributional, where outputs underrepresent the range of valid responses; and metacognitive, where models misjudge their own competence. The stakes are particularly high in agentic settings, where miscalibrated decisions can affect subsequent actions and the outcome of an entire task. We argue that calibration is essential for evaluating not only what models can do, but also how reliably they do it. We call for calibration metrics to become standard in benchmark reporting, for training methods that preserve uncertainty and diversity, and for interaction designs that communicate model confidence to downstream decision-makers.
