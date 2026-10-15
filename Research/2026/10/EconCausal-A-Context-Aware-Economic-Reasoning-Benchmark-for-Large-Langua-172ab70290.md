---
title: "EconCausal: A Context-Aware Economic Reasoning Benchmark for Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.07231"
tags: ["EconCausal", "因果推理", "基准"]
---

# EconCausal: A Context-Aware Economic Reasoning Benchmark for Large Language Models

构建含10490个上下文标注因果三元组的EconCausal基准，发现源与目标效应符号相反时模型准确率从约84%降至44.27%。

[阅读原文](https://arxiv.org/abs/2510.07231)

## 内容

arXiv:2510.07231v5 Announce Type: replace
Abstract: Socio-economic causal effects depend heavily on their institutional and environmental contexts. The same intervention can produce different, even opposite, effects across regulatory regimes, market conditions, time periods, or populations. This poses a challenge for large language models (LLMs) in decision-support roles: can they infer the direction of a causal effect under a specified context, and revise that judgment when the context changes?
To address this, we introduce EconCausal, a large-scale benchmark of 10,490 context-annotated causal triplets extracted from 2,595 high-quality empirical studies in top-tier economics and finance journals, constructed through a rigorous four-stage pipeline with multi-run consensus, context refinement, and multi-critic filtering.
Across 19 models, we observe source-sign over-transfer in cross-context prediction. While top models reach ~84% accuracy in single-context prediction, mean accuracy is 74.75% overall but drops to 44.27% when source and target signs disagree. On these cases, accuracy is 11.54 percentage points (pp) lower with the signed source example than with the target input alone. Mean accuracy is below 60% under corrupted source signs. Models also struggle to predict study-reported nonsignificant effects (19.16% accuracy).
The dataset and benchmark are publicly available at https://anonymous.4open.science/r/econcausal-benchmark-6F12.
